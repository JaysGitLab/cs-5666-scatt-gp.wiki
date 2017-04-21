# What went  well

# Could've gone better

# Action items (TODO for future iterations)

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