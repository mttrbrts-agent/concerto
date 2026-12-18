**Title:** RFC: Function signatures for templates using `@Returns`, `@Declines` and `@Emits` decorator factories

## Summary

Templates need to declare the APIs they implement, and those APIs are function signatures that should be type-checked. This RFC proposes:

- Model each function as a `transaction`: the transaction is the request, and decorators describe the rest of the signature. Each decorator takes exactly one argument.
- Treat a versioned namespace as an API, so no model ever needs a list of interfaces.
- Implement the decorators with Concerto's existing `DecoratorFactory` hook, an approach Hyperledger Composer used for `@returns`.

This needs no changes to the CTO grammar, the metamodel or `Decorator.getArguments()`.

It supersedes #1640 and the pull requests that implement it (#1641, #1642).

## Motivation

#1640 asked for `@Implements(PaymentMandateApi, AgentDelegationApi)` on a template. We looked at three ways to let a decorator carry a list. Each one has a significant cost:

| Design | Problem |
|---|---|
| A trailing array property takes the remaining arguments (#1640) | Only one list per decorator, and only in the last position. Validation orders properties required-first, so "last" is ambiguous. Optional properties before the list make arguments ambiguous. If array literals are ever added, there would be two syntaxes for the same thing. |
| Array literal `@Implements([A, B])` | Changes the metamodel (`DecoratorArray`) and the shape of `getArguments()`. There are at least four places where an unknown argument is silently dropped: `Decorator.process`, `dcsconverter`, `decoratorextractor` and `concertinoSerializer`. It also needs a new concertino spec version. |
| Repeated `@Implements(A) @Implements(B)` | Concertino's `MetadataMap` is keyed by decorator name, so repeated decorators overwrite each other silently. The meaning of decorator command set `UPSERT`/`APPEND` changes, `getDecorator(name)` only returns the first, and each decorator would need to opt in with something like `@Repeatable`. |

Going back to first principles: the list of APIs is not decorator metadata. It describes what the template's logic does. Whether the logic conforms to those APIs can only be enforced by type-checking the logic, not by annotating the model.

We also considered first-class `operation`, `interface` and `service` declarations, in the style of Smithy. That is a possible future direction, but it changes the scope of the language and touches every consumer of the metamodel. The design below maps onto it mechanically if we go that way later.

## Design

### 1. Function signatures

```cto
namespace org.example.payments@1.0.0

import <functions-namespace>.{Returns, Declines, Emits}

@Returns(AuthorizationResult)      // or @Returns(String), @Returns(Mandate[])
@Declines(PaymentDeclined)         // several kinds of decline: use an abstract supertype
@Emits(PaymentEvent)               // several event types: use an abstract supertype
transaction AuthorizePayment {
  o Double amount
  o String currency
}
```

- **Transaction:** the request. Each function takes a single request object, so parameter lists are never needed.
- **`@Returns(T)` / `@Returns(T[])`:** the response type. `T[]` uses the existing `isArray` flag on `DecoratorTypeReference`, which was originally added for Composer's `@returns(Asset[])`.
- **`@Declines(T)`:** the typed business refusal the function can return. It is an expected outcome, not a runtime fault.
- **`@Emits(T)`:** the event the function can emit.
- **Lists become types:** every decorator takes one argument. Where a function can decline in several ways or emit several events, an abstract supertype stands for the set.

### 2. An API is a versioned namespace

An API such as `org.example.payments@1.0.0` is the set of transactions in that namespace. Its version is the API's version, and `concerto-analysis` can already compare two versions for breaking changes. Request and response types that several APIs share go in a common namespace that each API imports.

### 3. Templates state which APIs they implement in their manifest

```json
"accordproject": { "implements": ["org.example.payments@1.0.0", "org.example.delegation@1.0.0"] }
```

Conformance is checked from the template's logic, not declared in the model.

## Changes to Concerto (concerto-core)

1. **Make decorator factories a `ModelManager` option.** Add `decoratorFactories` to `ModelManagerOptions` and register them in the constructor (`basemodelmanager.ts`). Keep `addDecoratorFactory()`. Today `Decorated.process()` builds decorators while the `ModelFile` is constructed, so a factory added after models are loaded never applies to them.
2. **Keep factories in derived model managers.**
   - Once factories are in `options`, `DecoratorManager.decorateModels`, `BaseModelManager.filter` and `ModelLoader` keep them automatically.
   - `DecoratorExtractor.extract` currently creates `new ModelManager()` with no options. It should pass the source manager's options. That also fixes it dropping `strict` and `decoratorValidation`.
3. **Define how factory-built decorators validate.**
   - Document `Decorator.validate()` as the extension point, and split out the generic check against the declared decorator concept so a subclass can replace it.
   - Expose `handleError` to subclasses.
   - Make `DecoratorFactory` a proper abstract TypeScript class.
4. **Fix the crash on primitive arguments in generic decorator validation.** `ModelFile.getType('String')` returns the string `'String'`, and the next line calls `typeDecl.getModelFile()`, which throws a raw `TypeError`. Both #1641 and #1642 added a guard for this, and it should land as a standalone fix.
5. **Add the decorator classes, opt-in and not registered by default.**
   - Classes: `ReturnsDecorator`, `DeclinesDecorator`, `EmitsDecorator`, and a factory that builds them.
   - Validation rules:
     - each takes exactly one type-reference argument;
     - they are only allowed on `TransactionDeclaration`;
     - types are resolved in `validate()`, not `process()`;
     - `@Emits` must resolve to an event;
     - `@Declines` must resolve to a concept.
   - Accessors: `getType()`, `isArray()`, `isPrimitive()`, `getResolvedType()`.
   - **Namespaced, to avoid clashes:** the factory matches on name in `process()`. In `validate()`, the decorator checks that it resolves to `<functions-namespace>.Returns` (and so on). If it doesn't, it falls back to generic behaviour, so a user's own `@Returns` keeps working.
   - Ship the model that declares these decorator concepts, loaded through an option in the same way as `addMetamodel`.
   - Put this code in concerto-core, exported, so the CLI, linter and VS Code extension can enable it with the same option and all validate the same way.
6. **Add a signature helper:** `getFunctionSignature(transactionDecl)` returns `{ input, output, outputIsArray, declines, emits }`, or `undefined` if the transaction has no `@Returns`.
7. **Tests and documentation:**
   - factories survive decorate, filter and extract;
   - a user decorator with the same name from another namespace is unaffected;
   - primitive and array return types;
   - each decorator is rejected on anything other than a transaction;
   - the fix for the primitive-argument crash.

**Compatibility:** all of this is additive. The `DecoratorExtractor` change fixes a bug in how options are passed on. There are no grammar, metamodel, concertino or `getArguments()` changes. It fits in a minor release.

## Out of scope (other repositories)

- **concerto-codegen (TypeScript target):** generate one handler interface per API namespace from `getFunctionSignature`, so `tsc` checks that a template's logic conforms.
- **Template engine:** register the factory, read `implements` from the manifest, and check that the logic has a handler for every transaction in each API namespace it lists.

## Open questions

1. **Namespace name:** should it match the vNext design?
2. **Default factory:** should the factory and its model be enabled by default in a future major version?
3. **Data with a decline:** should `@Declines` types extend a common base, for example to carry a reason code?
4. **Unannotated transactions:** do they count as fire-and-forget functions, or are they excluded from an API?
5. **Codegen:** which targets besides TypeScript need generated signatures?

## Prior art

- Hyperledger Composer had `@returns`, `@commit` and `@readonly` implemented as decorator factories (`composer-common/lib/returnsdecorator.js`), with the runtime checking return values (`composer-runtime/lib/engine.transactions.js`). Concerto still has the same `addDecoratorFactory` hook.
- Smithy has `operation` declarations with `input`, `output` and `errors`, and `service` declarations.

---
_Generated by [Claude Code](https://claude.ai/code)_
