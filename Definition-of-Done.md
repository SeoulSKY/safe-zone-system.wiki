# Definition of Done

* This is split into two sperate parts
  * The definition of what it means to be done to be able to be put into review
  * The definition of what it means for the task to be done and be able to be put into review

## Development

### In Review
* Developer
  * Ensure that the code is following the google coding standards
  * Ensure that the code following test driven development
  * Ensure that code contracts and comments are updated if required
  * Ensure that the design documents are updated if changes are made to the design in this task
  * Ensure that the code passes all existing CI tests 
    * If the code removes or comments out some CI tests comment with a good reason why that is
  * Ensure that the code does what the issue says it should
    * If there is an issue with the task, explain what the problem was and what has been done to address is
  * Ensure that the code has and follows code contracts
    * If there aren't any code contracts in this code, explain why they aren't needed
  * Ensure that the has assertions for all assumptions and to satisfy the conditions of the code contracts
    * If there aren't any assertions in this code, explain why they aren't needed
  * Ensure that the commits follow good commit message standards
  * List all the testing that has been done for this issue

### Done
* Have the PR be reviewed by at least 2 other team members
  * Reviewers
    * Ensure that the code meets the definition of done for in review
    * Check for any issues that could arise from this code being merged
  * Developer
    * Update the code according to any issues found by the reviewer
  
## Testing

### In Review
* Tester
  * Document whether these tests will be run automatically or manually in the end
  * Ensure that the all cases of the code/feature/system to be tested are covered
  * If the test will be run automatically, what infrastructure would we need to run them automatically
    * Document we currently have the infrastructure to automate these tests?
      * If we don't, what kind of infrastructure is needed?
  * If the code has been created, does the code pass the tests
    * Documented the test cases and the results of running them
    * If it does not run as expected, create and link bug reports

### Done
* Has been reviewed by 2 other team members
  * Reviewers
    * Ensure that the test cases meet the definition of done for in review
  * Tester
    * Update the test cases based on concerns found by the reviewers

## Documentation

### In Review
* Author 
  * Ensure the document contains what the task said to document
  * Ensure the document has everything that it is supposed to
    * Is there anything else that can be added that is not covered in the task?
  * Ensure that the document is appropriately written for the target audience
  * Ensure that the document has been proofread
    * Ensure that the document does not contain spelling errors
    * Ensure that the document does not contain and misleading or unclear sentence
  * Ensure the glossary has definitions for all terms that are unclear

### Done
* Has been reviewed by 2 other team members people
  * Reviewer
    * Ensure that the document meets the definition of done of in review
  * Author
    * Update the document with any changes from the reviewers

## Bug

### In Review
* Developer
  * Write code to fix the bug according to definition of done of development tasks
  * Ensure all reported instances of the bug have been fixed and verified to not occur any more
  * Document what caused the bug
  * Document if there's anything that could be done in the future to prevent adding another similar bug
  * Document all the testing that has been done fixing this bug
  * Document if any unit/regression tests were added

### Done
* Has been reviewed by 2 developers
  * Reviewer
    * Review the bug fix according to the definition of done of development tasks
    * Verify that there aren't any issues that could be introduced by this fix
  * Developer
    * Address any issues found by the reviewers

* Has been tested by a tester to ensure that the issue has really been fixed
  * Tester
    * Verify that on the latest version of the code, the bug is not reproducible
    * Verify that any additional issues that might have been broken with this fix were not introduced
  * Developer
    * Fix any additional issues found with this bug fix
