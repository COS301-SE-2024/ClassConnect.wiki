# Test Policy Document for ClassConnect

## 1. Purpose and Scope
The purpose of this test policy is to establish a structured and consistent approach to testing the ClassConnect platform. This policy ensures that the platform meets defined quality standards and delivers an engaging, immersive learning experience. It applies to all testing activities related to the ClassConnect website, built using SvelteKit, and encompasses all phases of the software development lifecycle.

## 2. Testing Principles
- **Quality Assurance**: Establish a culture of quality throughout the development process, emphasizing that testing is a shared responsibility among all team members.
- **User-Centric Focus**: Prioritize the needs and experiences of users by validating the platform's functionality, accessibility, and overall usability.
- **Continuous Improvement**: Foster an environment of iterative testing and learning from feedback to refine the platform continuously and adapt to user needs and emerging technologies.

## 3. Testing Objectives
- **Functional Validation**: Ensure that all features of the platform, including 3D models and interactive elements, function correctly and meet specified requirements.
- **Compatibility Testing**: Assess the platform's performance across various devices, operating systems, and browsers to ensure a consistent user experience.
- **Security Assurance**: Implement thorough security testing to safeguard user data, identify vulnerabilities, and ensure compliance with applicable regulations.
- **Usability Assessment**: Evaluate the platform's usability to enhance user engagement and improve learning outcomes.

## 4. Roles and Responsibilities
- **Test Lead**: Responsible for overseeing the testing process, defining testing strategies, coordinating test activities, and ensuring compliance with the test policy. Acts as the primary point of contact for testing-related queries.
- **Testers**: Execute test cases, document results, and report defects. Collaborate with developers to ensure timely resolution of issues and provide feedback on usability.
- **Developers**: Work closely with testers to address defects, provide insights into design decisions, and participate in test case reviews to ensure alignment with functionality.

## 5. Testing Levels
- **Unit Testing**: Conducted for individual components using Vitest. Each unit will be tested for expected outcomes based on defined inputs to verify correctness.
- **Integration Testing**: Focuses on the interaction between integrated components, ensuring they work together seamlessly. Tests will verify data flow and functionality across modules.
- **System Testing**: Comprehensive testing of the entire platform to validate overall functionality, performance, and security. This includes executing end-to-end scenarios that mimic real user interactions.
- **User Acceptance Testing (UAT)**: Engages end-users to validate the platform against their needs and expectations. UAT will occur in a production-like environment and involve user feedback sessions to gather insights on usability.

## 6. Testing Types
- **Functional Testing**: Ensure all features and functionalities work as intended, including user interactions with 3D models. Test cases will be derived from requirements and user stories.
- **Performance Testing**: Assess the platform's responsiveness and stability under various load conditions. Key metrics such as load times, stress limits, and scalability will be evaluated.
- **Security Testing**: Utilize ZAP for automated security testing to identify and mitigate vulnerabilities, including cross-site scripting (XSS), SQL injection, and other potential threats.
- **Usability Testing**: Conduct evaluations using Google Lighthouse and Google forms to assess usability, accessibility, and performance metrics. Focus on identifying areas for improvement to enhance the overall user experience.

## 7. Test Design and Execution
- **Test Case Design**: Test cases will be created based on acceptance criteria, user stories, and exploratory testing sessions. Each test case will include prerequisites, steps to execute, expected results, and post-conditions.
- **Automated Testing**: Emphasize automated testing for unit tests (Vitest) and end-to-end testing (Cypress) to improve efficiency and repeatability. Regularly review and maintain automated test suites to ensure they remain relevant.
- **Execution Environment**: All tests will be executed in a controlled environment to minimize external variables. Test results will be documented and reviewed during sprint retrospectives to inform future testing efforts.

## 8. Tools and Resources
- **Vitest**: For unit testing, ensuring individual components function as intended and validating business logic.
- **Cypress**: For end-to-end testing, providing a framework to simulate user interactions and validate user journeys.
- **ZAP**: For automated security testing, facilitating continuous security assessments throughout the development lifecycle.
- **Google Lighthouse**: For assessing usability and performance metrics, enabling actionable insights for improvement.

## 9. Defect Management
- **Defect Logging**: All defects will be logged in a defect tracking system in our case it will be GitHub Issues with clear descriptions, steps to reproduce, and severity levels.
- **Defect Prioritization**: Defects will be categorized based on their impact on functionality and user experience. Critical defects will be addressed immediately, while lower-priority defects will be scheduled for resolution in subsequent sprints.
- **Regular Review Meetings**: Weekly defect review meetings will be held to discuss the status of reported defects, identify trends, and adjust testing focus as necessary.

## 10. Tests
- Passing test action
![Screenshot from 2024-10-21 06-38-34](https://github.com/user-attachments/assets/8d7dd2dc-8e04-4952-bd8c-2e15ec49ed71)
