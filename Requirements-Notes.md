# General Requirement Statement Notes

A software requirement is a property that must be exhibited by something in order to solve some problem in the real world.

It is essential that they are verifiable.
Needs to have a priority rating to enable tradeoffs in face of finite resources and a status value to enable project progress to be monitored.

Uniquely identified so that they can be subjected to software configuration management over the entire life cycle of the feature and of the the software.

## Product and Process Requirements

A product requirement is a need or constraint on the software to be developed.

Example: “The software shall verify that a student meets all prerequisites before he or she registers for a course.”

A process requirement is essentially a constraint on the development of the software.

Example: “The software shall be developed using a RUP process.”

## Functional and Nonfunctional Requirements

**Functional requirements** describe the functions that the software is to execute; for example, formatting some text or modulating a signal. They sometimes know as capabilities or features. A functional requirement can also be described as one for which a finite set of test steps can be written to validate its behavior.

**Nonfunctional requirements** are the ones that act to constrain the solution. Nonfunctional requirements are sometimes know as constraints or quality requirements. They can be further classified according to whether they are performance requirements, maintainability requirements, safety requirements, reliability requirements, security requirements, interoperability requirements or one of many other types of software requirements.   

## Requirements Construct
[29148-2018.pdf](https://github.com/Edge-Locksmith-Services/Locksmith-website/files/10777505/29148-2018.pdf)
* Requirements are mandatory binding provisions and use ‘Shall’
* Non-requirements, such as descriptive text, use verbs such as ‘are’, ‘is’, and ‘was’. It is best to avoid using the term ‘must’, due to potential misinterpretation as a requirement.
* Statements of fact, futurity, or declaration of purpose are non-mandatory, non-binding provisions and use ‘Will’. ‘Will’ can also be used to establish context or limitations of use.
* Preferences or goals are desired, non-mandatory, non-binding provisions and use ‘Should’. They are not requirements.
* Suggestions or allowances are non-mandatory, non-binding provisions and use ‘May’
* Use positive statements and avoid using negative requirements such as 'Shall Not'
* Use active voice: avoid using passive voice such as 'it is required that'.
* Avoid using terms such as ‘shall be able to’.

## Characteristics of individual requirements

Necessary The requirement defines an essential capability, characteristic, constraint, and/or quality factor. If it is not included in the set of requirements, a deficiency in capability or characteristic will exist, which cannot be fulfilled by implementing other requirements.

Appropriate The specific intent and amount of detail of the requirement is appropriate to the level of the entity to which it refers (level of abstraction).  This includes avoiding unnecessary constraints on the architecture or design to help ensure implementation independence to the extent possible.
Unambiguous The requirement is stated in such a way so that it can be interpreted in only one way.

Complete The requirement sufficiently describes the necessary capability, characteristic, constraint, or quality factor to meet the entity need without needing other information to understand the requirement.

Singular The requirement should state a single capability, characteristic, constraint, or quality factor.

Feasible The requirement can be realized within entity constraints (e.g., cost, schedule, technical, legal, regulatory) with acceptable risk.

Verifiable The requirement is structured and worded such that its realization can be proven (verified) to the customer’s satisfaction at the level the requirements exists.

Correct The requirement must be an accurate representation of the entity need from which it was transformed.

Conforming The individual requirements should conform to an approved standard template and style for writing requirements, when applicable.

## Requirements language criteria

Vague and general terms shall be avoided. They result in requirements that are often difficult or even impossible to verify or may allow for multiple interpretations. The following are types of unbounded or ambiguous terms:

* superlatives such as ‘best’ and 'most'

* subjective language such as ‘user friendly’ , ‘easy to use’, and ‘cost effective’

* vague pronouns such as ‘it’, ‘this’, and ‘that’

* ambiguous terms such as adverbs and adjectives such as ‘almost always’, ‘significant’, ‘minimal’, and ambiguous local statements such as ‘or’ , ‘and/or’.

* Open-ended, non-verifiable terms such as ‘provide support’, ‘but not limited to’, 'and as a minimum'.

* comparative phrases such as ‘better than’ and ‘higher quality’

* loopholes such as ‘if possible’, ‘as appropriate’, and ‘as applicable’

* terms that imply totality such as ‘all’, ‘always’, ‘never’, and ‘every’

* Incomplete references not specifying the reference with its date and version number; not specifying just the applicable parts of the reference to restrict verification work.
