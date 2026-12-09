# 23.11.2026

Asked Gemini to summarize all relevant commands for me to use in the Terminal, so I can keep it easily accessible for later use.
Asked Gemini to explain what the difference between the example from Noroff using ESLint and Prettier in the package.json file, more specifically the use of
{
"lint-staged": {
"_.js": ["prettier --write", "eslint --fix"],
"_.html": ["prettier --write"]
}
}

vs. the original version that followed the forked version. I understood that the order in which the formatting was written in is of huge importance, and that eslint and prettier will compete with each other unless rules are specified. I learned that the Eslint should run before prettier, as eslint goes over logics/error, it also formats the code. If prettier runs first, then the Eslint --fix runs after, then the formatting will potentially be changed after.
In this explanation I was also tipped to add html to the "lint-staged" code, as it will render the index.html file too.

Had some issues with installing husky after using "npx mrm lint-staged", and Gemini reminded that I can directly install the dependencies using "npm install -D husky lint-staged", which fixed the problem.

Got a warning about LF would be replaced by CRLF the next time Git touches package.json, and asked what this means. Learned that it changes it because my OS is Windows. I learned that it _could_ cause trouble with .husky/pre-commit and .prettierrc.

As I have never added stuff to .gitignore before, I asked Gemini if my file looked good, and I had added it correctly. Was reminded that I need to use "git add . " to save them.

# 09.12.2026

Asked Gemini to verify my commits I'd use for any sub branches to the workflow branch. Was given good feedback and a couple of corrections on some typos.
Main reason for asking this is because I'm not too used to create PR, as I've only just pushed to main working as a solo dev. In previous teamwork I was not doing any PR, only supporting any reviews. This is overall still quite new way to work for me.
