We are working on the "Is It Urgent?" assignment for an AI agent design and development course.



The current working directory is the project root. All required materials are already located here. Do not create another project directory.

### 1. Project setup

- Extract the supplied ZIP archive without modifying the original files.
- Initialize a local Git repository if one does not already exist.
- Create a `.gitignore` to exclude secrets, credentials, caches, and temporary files.
- Create `prompt.md` and record this prompt verbatim.

### 2. Understand the assignment

- Read the assignment instructions and both lecture presentations.
- Read `genesis_prompt.txt` without modifying it.
- Review only the 16 training examples in `messages.csv`. Do not analyze the holdout examples.
- Identify potential unwritten rules supported by multiple training examples.
- Identify the reference notebooks used in class.

### 3. Report

Provide a concise summary of:

- Assignment requirements.
- Required deliverables.
- Recommended implementation sequence.
- Instructor requirements versus proposed implementation decisions.
- Missing information or blockers.

### Constraints

- Follow the instructor's approach and keep the solution simple.
- Do not write implementation code yet.
- Do not modify the genesis prompt.
- Do not run experiments or make API calls.
- Do not create or publish a remote GitHub repository yet.
- Do not use additional agents or expensive reviews unless explicitly requested.
- Do not invent missing information.

wait for my approval before proceeding.

The initial setup and assignment analysis are approved.



Before implementation, complete the following tasks:

### 1. Review the instructor's reference notebooks

Repository:\
[https://github.com/ronihorowitz/self-improving-agent](https://github.com/ronihorowitz/self-improving-agent)



Review:

- 1-upload-examples.ipynb
- 2-first-experiment.ipynb

Identify:

- The libraries and model used.
- How the LangSmith dataset and splits are created.
- How structured output is implemented.
- How evaluators are defined.
- How experiments are executed and results are retrieved.

Explain how these patterns should be adapted to our assignment. Prefer the instructor's existing implementation patterns over unnecessary alternatives.



If the notebooks are inaccessible, report the blocker rather than guessing.

### 2. Create AGENTS.md

Include these project rules:

- Prefer simple solutions and minimal dependencies.
- Follow the instructor's reference notebooks.
- Avoid unnecessary tool calls and repeated file reads.
- Do not use additional agents or expensive reviews unless explicitly requested.
- Perform normal self-checks.
- Never expose API keys or credentials.
- Preserve the original genesis prompt.
- Never analyze or evaluate holdout examples.
- Distinguish instructor requirements from implementation decisions.
- Keep explanations concise and respond in Hebrew.

### 3. Prepare the implementation plan

Describe the proposed notebook structure, functions, data flow, model choice, evaluator tests, and experiment execution order.



Verify the existing .gitignore and append this prompt verbatim to prompt.md.



Do not implement the notebook, run experiments, make model API calls, or publish the repository yet.



Respond in Hebrew and wait for approval.



Also review the instructor's AGENTS.md and CLAUDE.md files before creating our own AGENTS.md. Adapt only the relevant guidelines to our assignment.

The implementation plan is approved, with two clarifications:

- Keep the model configurable. Verify its availability and pricing before running the genesis experiment.
- If an existing LangSmith dataset does not match the expected data, stop with a clear error. Do not delete, overwrite, or duplicate existing examples.

Save the approved implementation plan in a concise `plan.md`, including the instructor's implementation patterns, required evaluator tests, expected baseline scores, and submission requirements.



Append this prompt verbatim to `prompt.md`.



Do not implement or execute the notebook yet. I will start a new session for implementation.


Read `AGENTS.md` and the approved `plan.md`.



Implement the complete Google Colab notebook according to the approved plan and the instructor's reference implementation.



Requirements:

- Preserve the original dataset and genesis prompt.
- Include all required evaluator tests.
- Make the notebook runnable from a fresh Colab session.
- Keep the implementation simple and clearly documented.
- Perform local syntax and evaluator checks without external API calls.
- Do not execute LangSmith experiments or call the model yet.
- Do not publish the GitHub repository yet.
- Append this prompt verbatim to `prompt.md`.

Report the files created, checks performed, results, and any remaining blockers.



Respond in Hebrew and wait for approval before executing the notebook.
Check the current Git status and commit history.

Verify that no secrets or credentials are included. Append this prompt verbatim to `prompt.md`.

Create a local Git commit containing the current project files with the message "Implement initial Maple Court evaluation notebook".

Do not push or publish the repository.

Respond in Hebrew.

Verify that the repository contains no secrets, credentials, or unnecessary course materials.

Check Git author email privacy before publishing.

Create a private GitHub repository named `EX10_maple-court-agent` and push the project to it.

Append this prompt verbatim to `prompt.md` and commit the update.

Provide the GitHub repository URL and the direct Google Colab notebook URL.

Respond in Hebrew.

Read `AGENTS.md`, `plan.md`, the original assignment instructions, and the executed notebook with its saved outputs.



Create `findings.md` according to section 6 of the assignment, limited to one page.



Include:

- A table with the actual scores of both experiments.
- The number of early and late genesis mistakes.
- The most concerning mistake and why.
- At least three unwritten rules, each supported by exact quotes from at least two training messages. Compare all 16 training examples with the original handbook, not only the mistakes.
- A nontechnical message to Ruth in 2–3 sentences explaining whether the agent is ready to work at night.

Verify that the findings match the notebook outputs and LangSmith screenshots.



Do not invent evidence or analyze holdout examples.\
Do not modify the original genesis prompt or overwrite the executed notebook.\
Do not run experiments or implement the bonus yet.



Append this prompt verbatim to `prompt.md`.



Write the findings in Hebrew. Report any discrepancies or missing information and wait for approval before committing or pushing.

I have downloaded the executed notebook with its saved outputs into the project directory.



Verify that:

- The notebook contains the saved outputs of both experiments.
- All five genesis mistakes and scores match findings.md.
- All mandatory submission files are present.
- No secrets or credentials are exposed.

Append this prompt verbatim to prompt.md.



Commit and push the completed mandatory assignment to GitHub. Create a Git tag named `mandatory-complete` to preserve this version.



Keep the repository private for now.



Do not rerun experiments, modify the genesis prompt, or implement the bonus yet.



Respond in Hebrew.

Read AGENTS.md, plan.md, findings.md, and the completed mandatory notebook.



Implement the optional by-hand bonus from the assignment.



Requirements:

- Preserve the mandatory-complete Git tag and all mandatory submission files.
- Create a separate notebook named maple_court_bonus.ipynb.
- Do not overwrite maple_court.ipynb or modify genesis_prompt.txt.
- Create an improved prompt by adding exactly one rule to the original prompt:

  "Increase the urgency by one level when a resident's vulnerability, such as infancy or advanced age, makes the reported problem significantly more serious. The maximum urgency level is now."
- Keep the rest of the original prompt unchanged.
- Reuse the same model, dataset, evaluators, and experiment settings.
- Run only the new by-hand experiment when the bonus notebook is executed in Colab.
- Compare its results against the existing genesis experiment without rerunning genesis or always-now.
- Compare both evaluation metrics and the number of early and late mistakes.
- Identify corrected mistakes, remaining mistakes, and regressions across all 16 training examples.
- Pay particular attention to the Dana and Walter cases.
- Use only the 16 train examples. Never evaluate holdout.
- Prepare a separate bonus_findings.md after actual results are available.

Perform local checks without external API calls.



Append this prompt verbatim to prompt.md.



Do not execute the experiment, commit, push, or make the repository public yet.



Respond in Hebrew and wait for approval.

Approved.

Verify that the bonus notebook has all the required dependencies and access to the saved genesis results.

Append this prompt verbatim to prompt.md.

Commit and push the bonus notebook and updated prompt.md to GitHub.

Preserve the mandatory-complete tag and all mandatory submission files unchanged, except for the required prompt.md append.

Keep the repository private.

Do not execute any experiments.

Provide the direct Colab link for the bonus notebook and specify which files I need to upload manually.

Respond in Hebrew.

Finalize the optional bonus and prepare the assignment for submission.

- Read the executed bonus notebook and LangSmith screenshots.
- Create bonus_findings.md in Hebrew.
- Compare genesis and by-hand using both metrics.
- Explain the corrected Dana and Walter cases, the Helen regression, and the remaining mistakes.
- Verify all findings against the actual outputs.
- Explain whether the improvement hypothesis was achieved.
- Preserve the mandatory notebook, findings.md, original genesis prompt, and mandatory-complete Git tag.
- Append this prompt verbatim to prompt.md.
- Verify all submission requirements against the original assignment instructions.
- Scan the repository and Git history for exposed secrets, credentials, and private information.
- Commit and push the completed bonus.

Do not rerun any experiments or modify the prompts.



Keep the repository private until I approve publication.



Provide the final submission checklist and GitHub and Colab links.



Respond in Hebrew.
