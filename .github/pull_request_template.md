## Summary

Provide a concise description of the changes introduced in this pull request and the problem they solve.

## Related Issues / Tickets

Closes #(issue number) or Related to #(issue number)

## Type of Change

Please mark the options that apply:

- [ ] **Bug fix** (non-breaking change fixing an issue)
- [ ] **New feature** (new factor, optimizer, geometry primitive, or wrapper)
- [ ] **Breaking change** (API, ABI, or serialization change)
- [ ] **Performance** (speed or memory optimization)
- [ ] **Documentation** (updates or additions to documentation)
- [ ] **CI / Build** (updates to CMake, packaging, or GitHub Actions)

## Affected Components

- [ ] Core C++ Library (`gtsam/`, `gtsam_unstable/`)
- [ ] Python / MATLAB Wrappers (`python/`, `wrap/`)
- [ ] Build / Packaging / CI (`CMakeLists.txt`, `.github/`)

## Testing & Verification

Describe the testing performed to verify these changes:

- [ ] **Unit Tests**: CTest / CppUnitLite tests pass for modified modules
- [ ] **Downstream Integration**: verified with `mimosa` / `gtsam_points` (if applicable)
- [ ] **Formatting**: `clang-format` passes

## Checklist

- [ ] My code adheres to the project's coding and style standards.
- [ ] I have updated corresponding documentation (e.g., `README.md` or `docs/`) where necessary.
- [ ] If this change requires updating pinned versions in `oprones_full_autonomy`, I have opened or planned a corresponding manifest update (`repos/*.repos` and `repos/*_exact.repos`).
- [ ] I have checked that no credentials, tokens, or sensitive information are introduced.
- [ ] All automated PR checks pass on GitHub Actions.
