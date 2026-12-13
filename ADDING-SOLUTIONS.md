# Adding a solution

## Choose a filename

Use the folder from the [topic index](README.md#topics). Keep the problem source and ID in the filename when available. Use lowercase words separated by hyphens.

| Source | Example path |
| --- | --- |
| LeetCode | `03-Arrays/lc-0001-two-sum.cpp` |
| Codeforces | `01-Learn-the-Basics/cf-4a-watermelon.cpp` |
| Standalone implementation | `02-Sorting-Techniques/merge-sort.cpp` |

These paths illustrate the naming convention. Create a topic folder when adding its first file. In the README, change the folder entry from plain text to a relative link, for example `[03-Arrays/](03-Arrays/)`.

## Explain the key decision

Copy this comment above the implementation. Replace the prompts with details from the solution and link to the original problem instead of copying its statement.

```cpp
/*
Problem: <name and original URL, if available>
Idea: <what makes the algorithm correct?>
Time: <bound and what n represents>
Auxiliary space: <extra memory, including the recursion stack>
Edge case: <input, expected result, and why it matters>
*/
```

For a tricky problem, add a sentence about a simpler approach and the bottleneck that led to this one.

## Test the solution

- **Online judge** — Submit the function or class with the expected signature. Check an ordinary input, a boundary case, and a case that could break the approach.
- **Standalone program** — Compile the individual file with warnings enabled and run it with the same cases. For small inputs, compare against a simple reference implementation when practical.

For example, to test a standalone merge sort program, run these commands in PowerShell from the repository root with a C++17 build of `g++`.

```powershell
g++ -std=c++17 -Wall -Wextra -O2 .\02-Sorting-Techniques\merge-sort.cpp -o .\solution.exe
if ($?) { .\solution.exe }
```

## Share the change

Stage only the solution and any index change. Review the staged diff for local paths, debugging output, and unrelated files before committing.

```powershell
git add -- 02-Sorting-Techniques/merge-sort.cpp README.md
git diff --cached
git commit -m "sorting: implement merge sort in C++"
```

Use the actual path and commit subject for each problem. In a clone of this repository, run `git status -sb` to check the branch. When the commit is ready to be public, `git push -u origin HEAD` pushes the current branch to GitHub.
