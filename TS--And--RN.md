# 1. Colors
 
###  * You need to use colors inline if you want to get DarkMode/LightMode changes

###  * Colors name should be the color variety and not the use of the color - 

 Ex:
 <br />

**Bad**  🔴

```
BLACK_BUTTON_BORDER_FOR_INSURANCE
```

 <br />

**Good**  ✅

```
LIGHT_BLACK
```

# 2. Redux
  
###   - Don't use direct access to store.getState() inside components, use useSelector.

Ex:
 <br />

**Bad**  🔴

```
 const { language } = store.getState()?.globalStateReducer?.globalState;
```

 <br />

**Good**  ✅

```
const { language } = useSelector((state: RootState) => state?.globalStateReducer?.globalState);
```

 <br />

###   - Each new reducer must be written with [Redux Toolkit](https://redux-toolkit.js.org/) only

 <br />

# 3. Interfaces 

 <br />

•	Do not add interfaces in existing components files or services, add interfaces into dedicated files into features folder or in @models if it is a general type used by many features

 <br />

# 4. General 

 <br />

•  Don't allow 'console.log' or 'console.error', use the new logger myAttLogger located in 'myAttLogger.ts'

 <br />

•  Use reasonable names for parameters and not const i or 'for(let i=0; i<10…..)'

 <br />

•  Return value type at the end of the function 

  <br />
  Ex: 

  <br />

const getPartOfDay = (): **string** => {... return "morning"}

 <br />

•  Generic components always will be in the top components folder, and make sure they don't tie the component to a specific feature. 

 <br />

•  For fallback labels use our i18n mechanism and there you need to include support with EN and ES.

 <br />

Ex:

 <br />

```
const { goodMorning, goodAfternoon, goodEvening, goodNight } = translate('welcomeCenter');
```

 <br />

•  Core business logic should be in the BE

 <br />

• Component logic will be in other file and not in the component file, for example WelcomeCenter.tsx the logic will be in WelcomeCenterLogic.ts

 <br />

• Short PR's

 <br />




