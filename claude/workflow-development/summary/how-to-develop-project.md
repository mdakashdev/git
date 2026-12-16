# File

- akta project workflow maintain kore kivabe korechilam seita ache. @workflow-way.md 
- project-hrms er ki think kore suru korechilam seita ache - @proj-hrms
- ei `how-to-develop-project` file ta latest, so eita ekhon follow korbe.

# Target

1. ei prompt cycle ta ke niye akta skill and agent banabo. [onek druto kaj ta korte hobe]
2. Unclear Requirements & Open Questions gulo jokhon sprint suru korbo tokhon answer dibo, jodi na dite pari tobe, 
   seita o akta list thakbe. 
3. amader akta kaj ache, ami akta sprint 20 stores niye kaj korlam, sei  kaj ta ke test korte hobe, tokhon business osongoti thakle
    seita feedback a nite cai sei sprint a, seita kivabe sequencialy kaj korabo, seta dekte hobe. 
4. bar bar html file / srs file change hole eita kivabe handle korbo 


# Summary

- AI workflow maintain kore project develop.
- Main power hocche - SRS

```control-prompt-answer
amar target chilo akta prompt hobe controlled, ami prompt ki dicci, aar ki diye ami output ki caitechi setao amar controll thakbe.
setar jonno akta master template use korte hobe, sekhane heading er jonno section use korte hobe. section er under a ki use hobe ta 
dynamic vabe bole dite hobe. 

example-CLAUDE-MASTER-TEMPLATE.md file. ja diye ami claude.md file create korechi. aar prompt ache 7-Claude.md
```

## Need Step to develop project using AI workflow 

> My goal is to develop the application by maintaining user stories and sprints.

1. Project Requirement to make SRS -> @prompt/1-Requirement-to-SRS.md
2. make ERD -> @prompt/2-ERD.md
3. make project scaffolding -> @prompt/3-Project-Scaffolding.md
4. make layout skeleton / blank layout -> @prompt/4-Layout-Skeleton.md
5. make product backlog -> @prompt/5-Product-Backlog.md
6. make stories -> @prompt/6-User-Stories.md
7. make claude.md -> @prompt/7-Claude.md
8. make sprint plan (using only prompt `go sprint-1`)
9. start sprint task
10. fix (or feedback (or design change (or stories change))) then kivabe eita thik korbo  
11. Docker (implement later)


---


amar prompt er moddhe emon vabe likha thakbe, jeno ami oi prompt diye ja caitechi sei gulo cover korei 
akta file create hobe - so prompt hobe controlled instruction. like ami caitechi claude.md file banabo 
sei file a 5 ta section thakbe, er baire kichu thakbe na.


3. scaffolding create - done
4. layout skelton - done
5. product backlog - done
6. user stories create kora - done
7. claude create - done
8. make sprint plan - done
9. start sprint task - done

# Example

* pnpm exec brickskit-skill --yes
