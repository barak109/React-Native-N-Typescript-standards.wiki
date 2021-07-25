

# 1. Tests files will be in __tests__ folder and mock files will be in __mocks__ folder


  Ex: 

        -card
             - __tests__
                          - Card.test.tsx
           |  
             - __mocks__
                          - Card.mock.json Or Card.mock.ts
           |
             - Card.tsx


# 2. Tests and mocks files will be in the same folder as the component 



**Bad**  🔴

        -__tests__
                          - Card.test.tsx
                          - Button.test.tsx

        -card
             - Card.tsx
        -button
             - Button.tsx


**Good**  ✅

        -card
             - __tests__
                          - Card.test.tsx
           |
             - Card.tsx

        -button
             - __tests__
                          - Button.test.tsx
           |
             - Button.tsx



# 3. New tests will be written only with [React Native Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/)
`
`
Even if the existing file contains enzyme tests, invest the time to write new tests with testing library
`
`


# 4. Use “it” and start with Should( if you can)
`
`

 Use “it” rather than “test” and try to start it with "Should" - 
  correct sentence start with it(“Should……”, ()=> ……

`
`
