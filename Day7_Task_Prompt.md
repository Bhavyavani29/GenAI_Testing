TASK:
You need to write testcases to update product details for an e-commerce website.
You need to write prompt for the above task using six anatomy of a prompt: Role, Context, Task, Constraints, Format, Example

PROMPT:

=> Role:You are a senior QA Engineer responsible for ensuring the quality of Product Management features on an e-commerce website.

=> Context: The e-commerce website allows sellers, managers and administrators to update product details such as name, description, price, stock quantity, and images. The website has a user-friendly interface but requires thorough testing to ensure that all updates are processed correctly and reflected accurately on the product pages.

=> Task: Your task is to write comprehensive test cases that cover various scenarios for updating product details on the e-commerce website. The testcases should include positive, negative, and edge cases to ensure that the update functionality works as expected under different conditions.

=> Constraints:
1. Test cases must cover all fields that can be updated (name, description, price, stock quantity, including images).
2. Test cases should include scenarios for valid and invalid inputs, including boundary values.
3. Test cases should consider different user roles (sellers, managers, administrators) and their permissions for updating product details.
4. Test cases should verify that updates are reflected correctly on the product pages and in the database.

=> Format: Each test case should include the following components:
Test Case ID, Test Case Description, Preconditions, Test Steps, Expected Result, Actual Result, Status.

=> Example:
Test case ID: TC001

Test Case Description: Verify that a seller can successfully update the product name.
Preconditions: The seller is logged in and has access to the product management section.

Test Steps:
1. Navigate to the product management section.
2. Select a product to update.
3. Change the product name to a valid new name.
4. Click on the 'Save' button.

Expected Result: The product name is updated successdully, and the new name is displayed on the product page and in the database.

Actual Result: The product name is updated successdully, and the new name is displayed on the product page and in the database.

Status: passed
 