Project Crucible is focused on testing and verification of server implementations of the HL7 [FHIR](http://hl7-fhir.github.io) specification.

**Public server:** http://projectcrucible.org

# We are actively looking for project contributors and maintainers! 

If you are new to open source, please check out [github's guide to contributing](https://guides.github.com/activities/contributing-to-open-source/), otherwise please start contributing by:
- Creating Issues
- Forking our repos and issuing pull requests
- Editing our Wiki
- Contributing to the [Crucible discussion on chat.fhir.org](https://chat.fhir.org/#narrow/stream/crucible)

# Guide to Crucible Architecture 101

Crucible is a Ruby on Rails application that is built to run on top of Mongo DB. The project has five main repositories:

- [Crucible](https://github.com/fhir-crucible/crucible): the Ruby on Rails application
- [Plan Executor](https://github.com/fhir-crucible/plan_executor): the library that contains and runs all the tests executed by Crucible. This can also be used as a separate command-line tool and integrated with Continuous Integration tools.
- [FHIR Client](https://github.com/fhir-crucible/fhir_client): this library implements the FHIR RESTful API including the extended operations (e.g. $everything).
- [FHIR Models](https://github.com/fhir-crucible/fhir_models): this library implements the FHIR Resources, FluentPath, and validation. Most of the code is auto-generated from the [StructureDefinitions and ValueSets produced by the official FHIR build](http://hl7-fhir.github.io/downloads.html).
- [FHIR Scorecard](https://github.com/fhir-crucible/fhir_scorecard): this library implements the rubrics used to score a Bundle representing a patient record.