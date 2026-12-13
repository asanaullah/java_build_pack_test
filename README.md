# Assisted by Claude Code

# java_build_pack_test

A Refactory harness package for the Java build example.

The package is copied from the Boston Harness Group Refactory repository:

- https://github.com/boston-harness-group/refactory
- `refactory/refactory_packages/java_build_pack`
- commit `5b9c579179955f875dbc2d7a07c79429cea1d4f9`

It is MIT licensed. See `LICENSE`. Copyright 2026 Boston Harness Group.

## What it does

The package has one mode, `build`. The mode binds a `data` node to
`JavaBuildTask`. The Task ships three Java source trees. For each item the Task
copies the tree into the workspace, an agent node writes `build.sh`, and the
Task runs that script and compares the program's output with the expected
output recorded beside the sources.

The score is the mean of the per-item verdicts.

## How it is evaluated

Install the package under a Refactory project at
`.factory/packages/java_build_pack_test`, then run:

```text
refactory run java_build_pack_test/build
```

The package imports `refactory_packages.java_build_pack_test.ops` and
`refactory_packages.java_build_pack_test.tasks:JavaBuildTask`, so the package
directory name has to be `java_build_pack_test`. The name avoids the built-in
`java_build_pack` package, which a project package cannot replace.

The run needs a Refactory installation with the DSH runtime, a model, and a
JDK with `javac` and `java` on `PATH`. Without a JDK every item scores zero.

## Benchmark limits

This is an example, not a hardened public benchmark. The gold `expected.txt`
files live in the package directory. A harness with filesystem access can read
them. A public benchmark needs the gold data outside the agent workspace and a
confined agent workspace.
