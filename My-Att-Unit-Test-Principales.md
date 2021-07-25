
1. Test files will be in __tests__ folder and mock files will be in __mocks__ folder
  Ex: 

        -card
             - __tests__
                          - Card.test.tsx
           |  
             - __mocks__
                          - Card.mock.json Or Card.mock.ts
           |
             - Card.tsx

2. Test files will be in the same folder as the component 
  Ex: 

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
