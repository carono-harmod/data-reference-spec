# Resource Reference

Identifier: harmod.data-reference
Version: 0.1.0 (draft)
Normative terms follow BCP 14 and the Harmod Specification Standard.

## Scope

This independently publishable capability defines its own data representation or behavior. It makes no assumptions about the source, the user interface, the recipient, or the application. No other module is required to use it. Refer to the machine-readable contract for its operation schemas.

## Requirements

DATA-REF-001: The receive operation accepts a nonempty opaque resource reference and optional opaque metadata and MUST return them unchanged.

DATA-REF-002: The module MUST NOT dereference, open, download, validate an external resource's existence, or grant access to it. Meaning and access are governed by independently adopted resource contracts.

DATA-COMMON-001: Implementations MUST declare limits and enforce authorization; reject invalid input or exceeded limits without implying persistence, delivery or processing. Optional metadata is opaque and never grants authority. Use INVALID_INPUT, RESOURCE_LIMIT and ACCESS_DENIED as applicable.

## Integration and conformance

The composition explicitly selects an implementation or adapter if this capability is needed. Merely installing it MUST NOT change other modules. The capability can be used by user-input, other sources, or no source at all. The portable cases are draft requirements, not executed test results. An implementation must pin this specification and demonstrate conformance.
