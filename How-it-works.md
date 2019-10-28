# How it works

## Starting

Well, its project init with one idea in head: [RAD](https://en.wikipedia.org/wiki/Rapid_application_development "Rapid Development Application") create by __NOT__ developers. Then, with this principle, use tools know is essentials (another is KISS).

## Building

### Create SpreadSheet

All it's starts with a spreadsheet (.xlsx or .ods that's not matters) you need a little [configuration](Configuration) into it. Ready?. From here, all is magic (...for you), generator will create from spreadsheet an application and for each book's sheet it will create many files, between others:

- [__Controllers__](Controllers): It depends from you configuration, but, by default is used [Symfony 4](https://symfony.com/) Framework
- [__Use Cases__](Use-Cases): Application use [Hexagonal Architecture](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) to works, because this, it are used to keep all concerns separated and enable migrations or change quicky.

