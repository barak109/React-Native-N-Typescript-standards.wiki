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
•	Do not add interfaces in existing components files or services, add interfaces into dedicated files into features folder or in @models if it is a general type used by many features


