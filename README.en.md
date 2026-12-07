# Behavioral Labor Economics and Field Experiments on Labor-Market Discrimination (Bertrand–Mullainathan Resume Audit)

- Date: 2026-12-07 23:09 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Empirical identification of labor-market discrimination has long been constrained by observational data: resume quality, experience, job-search channels and networks differ systematically across groups, so hiring or callback gaps cannot be cleanly attributed to employer bias. Field audit and correspondence studies send fictitious resumes that are otherwise matched but randomly vary a group cue to real job advertisements, estimating causal differential treatment under controlled conditions.

The landmark study is the resume audit experiment by Marianne Bertrand and Sendhil Mullainathan. Fictitious resumes were sent to help-wanted ads in Boston and Chicago newspapers, randomly assigned names sounding predominantly White or predominantly African American. The authors responded to more than 1,300 sales, administrative support, clerical and customer-service ads and sent nearly 5,000 resumes. White-sounding names received about 50 percent more interview callbacks (about 10 resumes per callback versus about 15 for African-American-sounding names). A higher-quality resume raised callbacks by about 30 percent for White names but by a much smaller margin for African-American names. The gap was consistent across occupations, industries and employer size, and the study found little evidence that employers were mainly inferring social class from the names.

The line brings behavioral-economics insights on psychological bias, attention and cultural norms into labor and organizational decisions, connecting to corporate governance, pay, poverty and bandwidth. In 2025 Bertrand and Mullainathan were named Clarivate Citation Laureates in Economics for joint research on racial discrimination, corporate governance, and other aspects of labor economics determined by psychology and culture. Neither has yet received the Sveriges Riksbank Prize in Economic Sciences; the 2026 economics prize went to Robert E. Hall and Michael Woodford for microeconomic foundations of macroeconomic stabilization, and the 2025 prize to Joel Mokyr, Philippe Aghion and Peter Howitt for innovation and economic growth.

## Proposition

The core open question is how to identify and decompose differential treatment in hiring when group cues are randomly assigned and resume quality is controlled. To what extent does the gap reflect taste-based discrimination, to what extent statistical discrimination, and to what extent behavioral mechanisms such as attention and stereotypes?

Formally, the candidate statement can be put as follows: in a design that randomizes the name cue, observes resume quality and holds other dimensions comparable across the two applicant groups, the conditional average treatment effect of the group cue on callback probability can be consistently estimated, and further decomposed into a preference channel, a statistical-inference channel and a behavioral-bias channel. The Lean 4 file in this repository only provides an open stub; no formal proof of this identification and decomposition is supplied.

## Expected Contribution

- Method: a replicable experimental design and causal-identification framework for hiring audits, algorithmic-hiring bias assessment and anti-discrimination enforcement.
- Policy: distinguishing the sources of differential treatment supports targeted hiring disclosure, anonymous application, resume screening and equal-opportunity policies.
- Theory: incorporating psychological and cultural factors into labor-market models explains why callback and promotion gaps may persist after discrimination is legally prohibited.

## Limits and Risks

- The outcome measure is interview callback, not the final hiring rate or wage gap; with search frictions, a callback gap need not translate proportionally into hiring or earnings gaps.
- Names are only an indirect cue to race; some employers may not notice the name or recognize its racial connotation, and the results do not represent the average situation of all African-American applicants.
- Newspaper help-wanted ads are only one job-search channel; hiring through social networks is outside the study's scope.
- The observed callback gap cannot be cleanly decomposed within this design into taste-based discrimination, statistical discrimination and behavioral bias; extrapolation to other countries, groups and jobs requires separate validation.
- Behavioral economics (Kahneman/Smith 2002, Thaler 2017) and labor economics (Card/Angrist/Imbens 2021) already have Nobel laureate lineages; this topic belongs to their empirical-identification and discrimination branch and should not be conflated with the awarded work.

## References

- Bertrand, M., and Mullainathan, S. (2004). Are Emily and Greg More Employable Than Lakisha and Jamal? A Field Experiment on Labor Market Discrimination. American Economic Review 94(4): 991-1013. DOI: 10.1257/0002828042002561. https://www.aeaweb.org/articles?id=10.1257/0002828042002561
- NBER Working Paper 9873 (July 2003). https://www.nber.org/papers/w9873
- Clarivate, Citation Laureates 2025 (Economics: David Autor / Lawrence F. Katz; Marianne Bertrand / Sendhil Mullainathan; Nicholas Bloom). https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
- Chicago Booth, Marianne Bertrand faculty profile. https://www.chicagobooth.edu/faculty/directory/b/marianne-bertrand
- Sendhil Mullainathan personal homepage (dual appointment in Economics and EECS at MIT, Peter de Florez Professor). https://sendhil.org/
- MacArthur Foundation, Sendhil Mullainathan, Class of 2002 Fellow. https://www.macfound.org/fellows/class-of-2002/sendhil-mullainathan
- MIT News, The sweet taste of a new idea (2025-05-19). https://news.mit.edu/2025/sweet-taste-new-idea-sendhil-mullainathan-0519

## Repository Structure

- README.md: Chinese summary (this repository's Chinese file).
- README.en.md: English summary aligned section by section with the Chinese version.
- Topic.lean: Lean 4 open-problem stub under namespace NobelDaily.
- lakefile.toml: Lake project configuration; the lean_lib is named NobelDaily.
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores build artifacts and the manifest file.
- CHANGELOG.md: bilingual release notes.

## Honesty Boundary

- Nobel-class candidacy is a selection judgement based on public research visibility, academic influence and existing milestone results. It is not a prediction of any prize in any year, and this repository does not claim original research findings.
- The cloud runtime has no Lean toolchain or Mathlib cache; a successful lake build is not guaranteed. The sorry in Topic.lean marks an open goal and does not represent a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## License

This topic repository is released under the Apache-2.0 license. When citing the facts and references collected here, the original papers and institutional sources remain authoritative.
