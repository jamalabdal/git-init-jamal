# Git Init Project

## Clone URL
`https://github.com/jamalabdal/git-init-jamal.git`

## Pull Request Link
`https://github.com/jamalabdal/git-init-jamal/pull/1`

## Why .env is never committed
The `.env` file holds sensitive information like API keys and database passwords. If I push this to a public GitHub repository, anyone can steal my secrets. By adding `.env` to `.gitignore`, Git deliberately ignores the file, preventing me from accidentally pushing it. 

## Git Log Proof
Here is the output of `git log --oneline --graph` proving the branch and merge:

```text
*   e1c37ad (HEAD -> main, origin/main) Merge pull request #1 from jamalabdal/update-intro
|\  
| * 9f89f70 (origin/update-intro, update-intro) Update intro with new sentence
|/  
* 6d3d305 Add .gitignore to protect secrets
* e46fd94 Add initial intro file for Jamal