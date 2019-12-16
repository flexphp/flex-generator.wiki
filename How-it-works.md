# How it works

## Starting

Well, its project init with one idea in head: [RAD](https://en.wikipedia.org/wiki/Rapid_application_development "Rapid Development Application") create by __NOT__ developers. Then, with this principle, use tools know is essentials (another is KISS).

## Building

### Create SpreadSheet

All it's starts with a spreadsheet (.xlsx or .ods that's not matters) you need a little [configuration](Configuration) into it. Ready?. From here, all is magic (...for you), generator will create from spreadsheet an application and for each book's sheet it will create many files, between others:

To request by WebServer:

- [__Controller__](Controllers) It use:
    - [__Request Message__](Request-Messages)
    - [__Repository__](Repositories) It use:
    - [__Use Case__](Use-Cases) It use:
        - [__Constraint__](Constraints)
        - [__Entity__](Entities)
    - [__Response Message__](Response-Messages)

To calls by console (or terminal):

- [__Command__](Commands) It use:
    - [__Request Message__](Request-Messages)
    - [__Repository__](Repositories) It use:
    - [__Use Case__](Use-Cases) It use:
        - [__Constraint__](Constraints)
        - [__Entity__](Entities)
    - [__Response Message__](Response-Messages)