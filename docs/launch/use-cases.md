# Kova · Five practical workflows

Start with a change you want to make and identify the first two crates to read. These recipes use example data. An interactive source map of a scaffold. Each pair is a reading suggestion. No service is started and no protocol behavior is simulated.

[Installation](../../README.md#get-started) · [Offline exercise](index.html) · [Captioned walkthrough](demo.mp4)

## 1. Read the node entry point

Start at the node manifest and locate its declared targets. Read runtime types beside the caller and record which calls are implemented. Keep a note of incomplete paths.

**Try it offline.** Choose **Read the node entry point** in the exercise and compare **Start here** with **Read next**. Follow the entry point into the runtime boundary.

## 2. Review a state change

Identify the state data types and find how execution refers to them. Record the expected input and output types for a small example. Mark any missing implementation.

**Try it offline.** Choose **Review a state change** in the exercise and compare **Start here** with **Read next**. Check both sides of the interface.

## 3. Trace an API request

Inspect the request type in the API crate. Look for its counterpart in the core module. Distinguish an intended request path from a tested one.

**Try it offline.** Choose **Trace an API request** in the exercise and compare **Start here** with **Read next**. An API signature is a starting point for reading.

## 4. Explore the SDK

Locate one CLI option in the source. Compare it with the corresponding Rust client types. Keep an example of a missing optional field beside a supplied value.

**Try it offline.** Choose **Explore the SDK** in the exercise and compare **Start here** with **Read next**. Read the consumer beside the SDK.

## 5. Inspect indexing

List the fields expected by the indexer and identify their possible sources. Check their representations in the state crate before documenting a mapping.

**Try it offline.** Choose **Inspect indexing** in the exercise and compare **Start here** with **Read next**. A source map identifies where to verify each field.

The downloaded JSON records the selected exercise, its inputs and its result. It is an illustration, not an import file for the application.
