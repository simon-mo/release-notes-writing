# Writing Style
* Write succintly and to the point, don't be marketing speak, but data point is good. 
* When writing release notes
    * Look up the PR if you are not sure about the details. The PR number at the end (#12345) can be looked up via https://github.com/vllm-project/vllm/pull/12345. To get the description, you just need to call https://api.github.com/repos/vllm-project/vllm/pulls/12345 and look at the `body` field.
    * Whether to include a commit
        * If it is significant and user facing, include it. 
        * If it is a small fix, don't include it. 
        * If it brings significant performance improvement, include it. 
        * If it is a new model always include it. But if it is just fixing a bug related the model, don't include it. 
        * When in doubt, put it in a separate section so human can decide. 
    * When writing the highlights, don't be too verbose. Focus exclusively on what users should know. 
    * Use `past-release-notes-highlights.md` as a reference for the style and sections to typically include.

# Release Notes Process
* Always use TodoWrite tool to plan and track progress through the commit analysis
* Process commits systematically in batches (20 commits per batch) to maintain quality
* Use subagents (Task tool) for parallel processing batches to accelerate work
* Create both a detailed analysis file and a consolidated highlights file
* Include specific performance metrics when available (e.g., "48% reduction", "3-15% improvement")
* Always create a "Borderline Commits for Human Evaluation" section for edge cases
* Categories to typically include: Engine Core, Model Support, Large Scale Serving & Performance, Quantization, API & Frontend, Dependencies, V0 Deprecation (if applicable)

# Additional Inclusion Criteria
* User experience improvements (CLI enhancements, better error messages, configuration flexibility)
* Breaking changes and deprecations (always include with clear impact description)
* Significant infrastructure changes (elastic scaling, distributed serving, hardware support)
* Major dependency updates (PyTorch versions, critical library updates)
* Binary/deployment improvements (size reductions, Docker enhancements)
* Experimental features with clear flags (--async-scheduling, new engine options)
* Default behavior changes (default models, configuration changes that affect all users)
* Hardware compatibility expansions (ARM support, new GPU architectures)

# Quality Verification Steps
* Verify performance claims by checking PR descriptions and test results
* Look up PRs for commits with unclear titles or missing context
* Double-check that all major user-facing changes are captured
* Ensure technical accuracy of descriptions, avoiding vague claims

# Section Organization Guidelines
* **Preferred section order**: Model Support → Engine Core → Hardware & Performance → Quantization → API & Frontend → Dependencies
* **Model Support first**: Most immediately visible to users, should lead the highlights
* **Group by user impact**: Hardware/performance should focus on what users experience, not internal optimizations
* **Provide usage context**: Include relevant flags, configuration options, and practical usage information
* **Technical detail level**: Explain what features enable rather than just listing technical changes

# Content Enhancement Patterns
* **Add usage flags**: Include CLI flags and configuration options where relevant (e.g., `--async-scheduling`)
* **Provide user context**: Frame technical changes in terms of user benefits (e.g., "startup time reduction")
* **Group related features**: Combine similar commits into coherent feature descriptions
* **Include borderline CLI/UX improvements**: CLI enhancements, help improvements, and default changes affect all users
* **Specify experimental features**: Clearly mark experimental features and how to enable them 


# Using files and standard process.
`ref-past-release-notes-highlight.md` can always be used as style and cateogry reference. Always read these first.
`0-current-raw-commits.md` is your raw input. 
`1-commit-analysis-draft.csv` is your workspace for commit by commit analysis for which commit goes into which section, whether can be ignored, and why. You can create auxilariy files in `tmp` folder. 
    * You should check each commit. They are put into rows in the CSV file. 
    * The CSV should have headers `title`, `pr number`, `user facing impact/summary`, `catgory`, `decision`, `reason`. Please brainstorm other fields as you see fit.
`2-highlights-note-draft.md` is your draft highlights. 
`3-highlights-note-edit.md` is the editted version of `2-highlights-note-draft.md`, that you should double and triple check with the raw commits + analysis. You can leave any uncertainty and doubts in the file, and we will discuss them together. 

In the end we don't want to miss any important changes. But also don't want to spam the notes with unnecessary details. 






