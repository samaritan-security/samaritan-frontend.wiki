1. grab a component off the project board to work on
2. add a page to the component documentation folder in the google drive for the component. design a screen sketch, list all the components that are gonna be on the page and what you're going to use for it (antd component, custom component, whatever). if it has an input, list the range that it should accept. these pages help when we need to do testing/integration
3. checkout branch for feature and develop component individually using storybook (npm run storybook)
4. add tests to XX.test.tsx file for the component. https://testing-library.com/docs/react-testing-library/intro. make sure all tests pass. (npm run test)
4. make pull request. when looking over pull requests look for places to make code more readable and check that everything makes sense
5. merge page into master
6. do qa check to make sure page looks like the screen sketch and that inputs are all correct
7. integrate into app