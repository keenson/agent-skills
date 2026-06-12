# agent-skills
custom skills for my agentic workflow


### Installing Skills
Skills are installed from repositories

Basic command:

```
npx skills@latest add <owner/repo>
```

Installing Only One Skill From a Repo
Some repos contain multiple skills.

Use:

```
npx skills@latest add <owner/repo> --skill <skill-name>
```



### Listing Installed Skills
To see installed skills:

```
npx skills list
```

This shows:

- Installed skills
- Target agent
- Install location
- Removing Skills

### To remove a skill:

```
npx skills remove <skill-name>
```

This deletes the skill from the local skills folder.
