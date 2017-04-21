# What went  well
* Added a Slack channel for more immediate communication
* Did a better job of defining tasks (more granular) for the story and issues in the project
# Could've gone better
* Better communication about changes to code done during iteration by different team members
* Waiting for final pull request approval before pushing to master
* Better workflow - merging master into current working branch before submitting pull request (and if changes to master are pushed after pull request has been submitted (before pull request merged)
# Action items (TODO for future iterations)
* Implement use of changelog so changes during iteration are documented
* Change workflow so developer adding count/submission functions also implements them in the report
# Agile principles
## Single Responsibility Principle
* Smell: Immobility. Refactored FileUtils methods out of Submission class (decoupling - can use FileUtils apart from Scatt).
* Smell: Needless complexity. Refactored Sprite fields and methods from Submission class.
## Open/Closed Principle
* Smell: Rigidity. Requirement to add block category counts for sprite caused need to refactor Sprite fields and methods from Submission class. Now open to extension for additional Sprite metrics, but closed to modification, as Submission class won’t need to be changed for this.
## Liskov Substitution Principle
* Considered idea of Sprite as subclass of Submission. But Sprite is NOT a Submission (it is part of a submission), so we did not implement.
## Other smells
* Smell: Needless repetition. Refactored getCountForStage code into separate private method that each type of stage count method calls to count that type of attribute in the JSON.
* Smell: Opacity. Refactored long methods into smaller ones, renamed variables and method names to be more clear.