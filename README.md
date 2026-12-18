# OverTheWire Bandit: Levels 5–8

**Cybersecurity Learning Portfolio | Linux File Discovery, Ownership and Text Processing**

## Overview

This repository documents my progression through three OverTheWire Bandit challenges, from Level 5 to Level 8. Each walkthrough contains the challenge objective, my step-by-step methodology, command breakdowns, original terminal screenshots, results and lessons learned.

Throughout these challenges, I moved from searching for files using their location and metadata to searching inside a text file and extracting a specific field. My goal is to build a strong foundation in Linux and practical cybersecurity problem-solving.

## Table of contents

- [Level 5 to 6 - File Discovery and Filtering](#level-5-to-6---file-discovery-and-filtering)
- [Level 6 to 7 - File Ownership and Error Redirection](#level-6-to-7---file-ownership-and-error-redirection)
- [Level 7 to 8 - Text Searching and Field Extraction](#level-7-to-8---text-searching-and-field-extraction)
- [Command reference](#command-reference)
- [Overall reflection](#overall-reflection)

## Challenge progression

| Challenge | Objective | Main tools |
| --- | --- | --- |
| Level 5 → 6 | Find a human-readable, non-executable file of exactly 1,033 bytes under a known directory. | `find`, `file`, `ls`, `cd`, `cat` |
| Level 6 → 7 | Locate a 33-byte file anywhere on the server by owning user and group. | `find`, error redirection, `cat` |
| Level 7 → 8 | Find the word millionth in data.txt and extract the adjacent password. | `grep`, `awk`, pipelines |

The evidence demonstrates successful password retrieval for each challenge. Password values are redacted for public sharing; subsequent logins are not shown.


---

## Level 5 to 6 - File Discovery and Filtering

### Overview

As part of my cybersecurity learning journey, I worked through Level 5 of the OverTheWire Bandit wargame. The challenge was to locate a password stored somewhere inside the `inhere` directory. Instead of manually opening every file, I used Linux file-search commands to identify the file using the given properties.

### Objective

Find the file that satisfies all three conditions:

- Human-readable content
- Exactly **1,033 bytes** in size
- Not executable

### Methodology

#### Step 1 — Navigate to the target directory

From the home directory, I first used `ls` to identify the `inhere` directory. I then changed my working directory:

```bash
ls
cd inhere
```

![Entering the inhere directory](images/level-05-to-06/01-enter-inhere.png)

*Evidence 01 — Entering the inhere directory.*

`cd` means change directory. Running it here made `inhere` the starting point for my search. The terminal prompt changed from `~` (the home directory) to `~/inhere`.

#### Step 2 — Inspect the directory contents

```bash
ls
```

![Listing the subdirectories in inhere](images/level-05-to-06/02-list-subdirectories.png)

*Evidence 02 — Listing the 20 candidate subdirectories.*

The output showed 20 subdirectories, from `maybehere00` to `maybehere19`. Because the password could be inside any of them, a recursive search was more efficient than inspecting each one manually.

#### Step 3 — Filter files using the challenge criteria

```bash
find . -type f -size 1033c ! -executable -exec file {} +
```

![Search command and resulting matching file](images/level-05-to-06/03-find-result.png)

*Evidence 03 — Running the filtered search and locating the text file.*

##### Command breakdown

| Component | Purpose |
| --- | --- |
| `find .` | Recursively searches the current directory and its descendants, including entries beginning with a dot. |
| `-type f` | Limits matches to regular files rather than directories or other file types. |
| `-size 1033c` | Matches files exactly 1,033 bytes in size. The suffix `c` means bytes. |
| `!` | Negates the next test. |
| `-executable` | Tests whether the current user can execute the file. Together, `! -executable` excludes executable files for that user. |
| `-exec file {} +` | Passes matching file paths to the `file` command in batches. `{}` is replaced with the paths and `+` allows multiple paths per invocation. |

The `file` command identifies file content types. It does not automatically filter for human-readable files in this command; instead, I inspected its output to confirm that the matching file was text.

**Terminal result:**

```text
./maybehere07/.file2: ASCII text, with very long lines (1000)
```

This identified `.file2`, inside `maybehere07`, as the candidate satisfying the size and executable-access filters. Its ASCII text classification supported the human-readable requirement. The reported line length of 1,000 characters is not the same as the total file size of 1,033 bytes.

#### Step 4 — Navigate to the matching file

```bash
cd maybehere07
ls
```

![Navigating to maybehere07 and inspecting its visible files](images/level-05-to-06/04-inspect-directory.png)

*Evidence 04 — Navigating to the matching directory and listing visible files.*

The regular `ls` output did not show `.file2`. This is because Linux treats names beginning with a dot as hidden entries, and `ls` does not display them by default.

An additional command I could use to verify the hidden file is:

```bash
ls -a
```

This command is a suggested verification step, not a command shown in my original screenshots.

#### Step 5 — Read the file and retrieve the password

```bash
cat ./.file2
```

![Reading the hidden file, with the recovered password redacted](images/level-05-to-06/05-read-file-redacted.png)

*Evidence 05 — Reading the hidden file; the password is redacted.*

`cat` displays a file's contents in the terminal. The `./` prefix refers to the current directory, while `.file2` is the hidden filename.

The command displayed the next-level password. I have redacted it from this public documentation to avoid exposing credentials and spoiling the challenge for other learners.

### Result

**Challenge objective completed:** I located and read the file at `~/inhere/maybehere07/.file2`, using the supplied file properties. The screenshots show the password retrieval; they do not show a login to Level 6.

### What I learned

- How to navigate and inspect Linux directories with `cd` and `ls`.
- How to perform recursive searches and combine file metadata tests with `find`.
- How to distinguish byte counts, executable access and file content classification.
- Why hidden filenames may not appear in ordinary directory listings.
- How to use `cat` to inspect the contents of a known file.
- Why documenting evidence while protecting credentials is important in cybersecurity.

### Reflection

This exercise taught me that effective cybersecurity work is not just about knowing commands; it is about understanding the problem, choosing the right filters and validating results. Rather than relying on trial and error, I used the given clues to narrow the search across multiple subdirectories and retrieve the target efficiently. I am continuing to strengthen my Linux and command-line skills as part of my cybersecurity journey.


---

## Level 6 to 7 - File Ownership and Error Redirection

### Overview

As part of my cybersecurity learning journey, I completed the password-retrieval objective in Level 6 of the OverTheWire Bandit wargame. This exercise built on my previous level's file-search skills by requiring me to search across the server using user ownership, group ownership and an exact file size.

### Level goal

Locate a file somewhere on the server that meets all three conditions:

- Owned by the user `bandit7`.
- Owned by the group `bandit6`.
- Exactly **33 bytes** in size.

![Bandit Level 6 to Level 7 challenge](images/level-06-to-07/01-level-goal.png)

*Evidence 01 — Original challenge requirements.*

### Methodology

#### Step 1 — Search the filesystem using the given properties

Unlike Level 5, where I knew the target was under the `inhere` directory, this challenge did not give me a specific starting directory. I started the search at the filesystem root (`/`) and combined all the required conditions in one command:

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

![Find command and matching path](images/level-06-to-07/02-find-result.png)

*Evidence 02 — The search identified the path of the matching password file.*

#### Understanding each part of the command

| Command component | Explanation |
| --- | --- |
| `find /` | Searches recursively from the root of the filesystem. It descends through accessible directories and can encounter permission-denied errors in restricted locations. |
| `-type f` | Limits the results to regular files, excluding directories and other file types. |
| `-user bandit7` | Matches files whose owning user is `bandit7`. |
| `-group bandit6` | Matches files whose owning group is `bandit6`. |
| `-size 33c` | Matches files containing exactly 33 bytes. The suffix `c` specifies bytes. |
| `2>/dev/null` | Redirects standard error (file descriptor 2) to `/dev/null`, discarding diagnostic messages while leaving standard output visible. |

The tests are combined by an implicit AND, meaning a result must satisfy every condition. When no other action is specified, `find` prints the matching path.

##### Why ownership matters

Linux associates files with an owning user and group. These identities are separate from the file's permission bits. In this challenge, I used owner and group as search criteria, not as proof that a file was readable. Whether I could read the resulting file depended on its permissions and my access rights.

##### Why I redirected standard error

Because searching from `/` can encounter directories that my account cannot access, the terminal may otherwise display many error messages. I used:

```bash
2>/dev/null
```

- `2` identifies standard error (stderr).
- `>` redirects that stream.
- `/dev/null` is a special device that discards data written to it.

Standard file matches are printed to standard output (stdout, file descriptor 1), so the matching path remained visible. Redirection does not grant additional privileges, fix errors or bypass permissions. It simply hides diagnostics, including errors other than permission denials. In real troubleshooting, I would avoid hiding relevant errors when investigating incomplete search results.

#### Step 2 — Identify the matching file

The output returned:

```text
/var/lib/dpkg/info/bandit7.password
```

This is an absolute path because it begins with `/`. The returned file was the candidate selected by all of my search conditions. I could refer to it from any current working directory without using `cd`.

#### Step 3 — Read the file contents

After identifying the path, I used the `cat` command:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

![Reading the matching password file, value redacted](images/level-06-to-07/03-cat-output-redacted.png)

*Evidence 03 — The cat command successfully displayed the file contents.*

The command reads the named file and writes its contents to standard output. Since I supplied the full absolute path, there was no need to navigate manually to its containing directory.

The password appeared in the terminal, confirming that I could read the matching file. I have redacted the value from the screenshots to avoid publishing credentials or spoiling the challenge for other learners.

### Final result

![Complete terminal workflow, with password redacted](images/level-06-to-07/04-complete-workflow-redacted.png)

*Evidence 04 — Complete search and retrieval workflow from the Bandit 6 session.*

**Objective achieved:** I located and read the next-level password file at `/var/lib/dpkg/info/bandit7.password`. The evidence demonstrates retrieval of the password; a login to Level 7 is not shown.

### Key skills developed

- Performing a recursive search from the root filesystem.
- Combining several search conditions using the Linux `find` command.
- Understanding the difference between file ownership, group ownership and access permissions.
- Filtering regular files by exact byte size.
- Understanding standard output, standard error and shell redirection.
- Using absolute paths and `cat` to inspect a selected file.

### Reflection

This challenge taught me to approach a broad file-search problem methodically. Instead of inspecting directories one at a time, I used the file's metadata to narrow the results. I also learned why separating useful output from diagnostic messages can make terminal results easier to interpret, while recognising that suppressing errors does not solve underlying access problems.

As I continue my cybersecurity learning journey, I am developing a stronger understanding of Linux file ownership, permissions and efficient command-line problem-solving.


---

## Level 7 to 8 - Text Searching and Field Extraction

### Overview

As part of my cybersecurity learning journey, I completed the password-retrieval objective for Level 7 of the OverTheWire Bandit wargame. This challenge focused on searching the contents of a text file, identifying relevant information and extracting a particular field using Linux command-line tools.

Previously, I had used `find` to identify files based on their metadata. In this level, the filename was already known, so I needed to search **inside** the file instead.

### Level goal

Locate the password for the next level in `data.txt`. The password is stored next to the word `millionth`.

![Bandit Level 7 to Level 8 challenge requirements](images/level-07-to-08/01-level-goal.png)

*Evidence 01 — Original challenge goal.*

### Methodology

#### Step 1 — Locate the matching line with grep

I started by searching for the keyword inside the file:

```bash
grep "millionth" data.txt
```

![Grep search returning the matching line, password redacted](images/level-07-to-08/02-grep-match-redacted.png)

*Evidence 02 — The matching line contains the word millionth followed by the password.*

##### Command breakdown

| Component | Purpose |
| --- | --- |
| `grep` | Searches text for a pattern and prints matching lines by default. |
| `"millionth"` | The search pattern. The double quotes pass it to grep as one argument. |
| `data.txt` | The file being searched. It is a relative path referring to the file in my current working directory. |

The basic command returned the complete matching line, consisting of the keyword followed by the password. Its output had this structure (password redacted):

```text
millionth    [PASSWORD REDACTED]
```

This proved that the relevant information was located. The first command was sufficient to find the password, but I refined it to obtain only the required value.

#### Step 2 — Match the whole word and extract the second field

```bash
grep -w "millionth" data.txt | awk '{print $2}'
```

![Whole-word grep and awk command returning the password, value redacted](images/level-07-to-08/03-awk-extraction-redacted.png)

*Evidence 03 — The refined pipeline prints the second field without the keyword.*

##### How the pipeline works

| Component | Purpose |
| --- | --- |
| `grep -w` | Restricts the match to a whole word. It avoids matching the pattern as part of a longer word. |
| `"millionth" data.txt` | Searches the specified file for the keyword. |
| `\|` | Passes the standard output of grep to the standard input of awk. |
| `awk` | Processes structured text line by line and divides each record into fields. By default, it treats runs of whitespace as field separators. |
| `'{print $2}'` | Prints the second field of each input line. Single quotes protect the awk program from shell expansion, so awk interprets `$2` as the second field rather than the shell's second positional parameter. |

The first field (`$1`) contains `millionth`. The second field (`$2`) contains the password. Since the matching line has this two-field structure, printing only the second field removes the keyword from the output.

Note that `grep -w` does not guarantee that the keyword is the first field or that only one line matches. Those conditions were supported by the output of my initial search. If another file had a different structure, I would inspect the results before choosing a field.

#### Step 3 — Verify the result

![Full terminal workflow including both commands, password values redacted](images/level-07-to-08/04-complete-workflow-redacted.png)

*Evidence 04 — The original search returns the full matching line; the refined pipeline returns only the password.*

Both commands identified the same password. The second command produced a cleaner result suitable for automated text processing because it extracted the exact field required.

**Objective achieved:** I located the next-level password in `data.txt` by searching for the word `millionth`, then extracted it with `awk`. The screenshots show password retrieval; they do not show a subsequent login to Level 8.

### Key skills developed

- Searching inside text files using `grep`.
- Distinguishing ordinary pattern matching from whole-word matching.
- Using a shell pipe to pass data between commands.
- Understanding whitespace-delimited fields and positional references such as `$1` and `$2`.
- Extracting a specific value using `awk`.
- Refining command output and verifying that the result retains the required information.

### Reflection

This challenge taught me that effective command-line work involves more than locating information. It also involves extracting the exact information needed from a larger text record. I first verified the relevant line using grep, then combined whole-word matching and awk field extraction to produce a cleaner result.

These techniques are useful foundations for cybersecurity tasks such as filtering log files and extracting relevant fields from predictable text output. I am continuing to develop my Linux command-line skills by solving challenges and documenting my approach.


---

## Command reference

| Command or option | What I learned |
| --- | --- |
| `ls`, `ls -a`, `cd` | Inspect visible or hidden entries and navigate directories. |
| `find .` versus `find /` | Choose the current directory or filesystem root as the search starting point. |
| `-type f`, `-size Nc` | Filter regular files and match an exact byte count (replace N with the desired number). |
| `! -executable` | Exclude files executable by the current user. |
| `-user`, `-group` | Match the owning user and owning group. |
| `-exec file {} +` | Identify the types of matched files in batches. |
| `2>/dev/null` | Discard standard-error messages without changing access permissions. |
| `cat` | Display a file's contents. |
| `grep`, `grep -w` | Search file contents for patterns or whole-word matches. |
| `\|` | Pipe the output of one command into another. |
| `awk '{print $2}'` | Extract the second whitespace-delimited field from each input line. |

## Overall reflection

These three exercises taught me to choose an approach based on the information available. When the directory was known, I restricted my search to it; when the location was unknown, I searched from the filesystem root using metadata filters. When the filename was known, I searched its contents and extracted the relevant information using a pipeline.

The progression strengthened my understanding of Linux file discovery, ownership, access permissions, standard streams and structured text processing. These skills are useful foundations for practical cybersecurity work, including investigating system files and analysing log data.

## Ethical use and disclosure

This portfolio documents an authorised educational environment, the OverTheWire Bandit wargame. The challenge screenshots are from the lab pages and the terminal evidence is from my own sessions. All passwords are intentionally redacted; no original unredacted screenshot is included in the repository package.

