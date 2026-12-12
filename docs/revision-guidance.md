<div class="section-3" markdown="1">
<style>
  .section-3 { counter-set: section 3; }
</style>

# Revision Guidance {.annex}

## Version Numbering {.annex}
When revising published standards, experts should consider the following questions when determining the next version number:

- Does the change **break** interoperability of core functionality contained in older versions of the standard? If yes, the major version number should be incremented.
- Does the change **break** interoperability for any other functionality contained in older versions of the standard? If yes, the minor version number should be incremented.
- Does the change add new functionality? If yes, the minor version number should be incremented.
- Does the change deprecate functionality that was previously interoperable? If yes, the minor version number should be incremented.
- Otherwise, the patch version number should be incremented. This includes any of the following when all of the above answers are "no":
    - Bug fixes
    - Clarifications
    - Addressing ambiguities that resulted in a lack of any significant interoperability
    - Addressing ambiguities to reflect interpretations of the standard prior to different interpretations being deployed (i.e., "nipping in the bud")

## Priorities {.annex}
When considering whether to release a revision, experts should consider the following questions:
- How “critical” is the proposed change?
- Does a delay result in potential deployments that are not interoperable?
- Are other revisions underway; should this revision be combined with other revisions in a single release?
- What deployment deadlines exist that are affected by the proposed change?
