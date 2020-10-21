We all want to have codebases that are easy to maintain, so we start out with the best of intentions to make our codebase (or our corner of the codebase) maintainable and easy to understand. Over time, as a codebase grows, it can become more and more difficult to manage dependencies.

I like to keep my codebases manageable for not only me (the one who wrote it), but also my teammates, future maintainers, and myself in 6 months. I think we can all agree that this is a great ideal that we should strive for in our codebases. There are a lot of different tools and techniques at our disposal to accomplish this, and I think the best way to achieve it is to make common standards for the team.



<p align="center">
So if you want your team to code like this guy, set and follow conventions.
</p>

<p align="center">
  <img src="https://www.reactnative.guide/assets/images/6/6.0/convention.gif" />
</p>



## React Native

### 1. Keep components small and function-specific 🤏

As we all know, with React, it’s possible to have huge components that execute a number of tasks. But a better way to design components is to keep them small. Ideally, a single component should render a specific bit of your page or modify a particular behavior. There are many advantages to this:

* Function-specific components can be standalone, which makes testing and maintenance easier.
* Each small component can be reused across multiple projects.
* Components executing general functions can be made available to the community.
* With smaller components, it’s easier to implement performance optimizations.
* It’s easier to update smaller components.
* Bigger components have to perform harder and may be difficult to maintain.

**Bad**  🔴
```js
const Card = ({}: ): React.ReactElement => {
   
    const renderCircle = () => {
        return (
           <View><View/>
        );
        };
  
      const renderHoursText = () => {
        return (
          <Text maxFontSizeMultiplier={blabla} style={blabla}>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[
              styles.hoursTextStyle,
              {
                color: isOpen
                  ? Colors((isDarkMode && isSelected) ? 'dark' : 'light').DARK_GREEN
                  : Colors((isDarkMode && isSelected) ? 'dark' : 'light').DARK_RED
              }
            ]}>{isOpen ? openLabel : closedLabel}</Text>
            {blabla}
          </Text>
        );
      };
  
      const renderInfoText = () => {
        return (
          <Text maxFontSizeMultiplier={blabla} style={blabla}>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[
            ]}>{isOpen ? openLabel : closedLabel}</Text>
            {blabla}
          </Text>
        );
      };

    return (
    <View style ={styles.cardStyle}>
    {renderCircle()}
    {renderHoursText()}
    {renderInfoText()}
    </View>
  };
```


**Good**  ✅
```js
import Circle from './components/Circle'
import HoursText from './components/HoursText'
import InfoText from './components/InfoText'


const Card = ({}: ): React.ReactElement => {
   
   
    return (
    <View style ={styles.cardStyle}>
    <Circle>
    <HoursText>
    <InfoText>
    </View>
  };
```



### 2. File organization - All files related to any one component should be in a single folder

If there’s any small component used by a particular component only, it makes sense to keep these smaller components all together within that component folder. The hierarchy will then be easy to understand – large components have their own folder and all their smaller parts are split into sub-folders. This way, you can easily extract code to any other project or even modify the code whenever you want.

```
-compName(folder)
 -tests(folder)
 -componentes(folder)
  -smallcomp0(folder)
   -smallSmallcomp.tsx
  -smallcomp1.tsx
  -smallcomp2.tsx
 -utils(folder)
 -compName.tsx
```

### 3. Put style in 'StyleSheet.create'

**Bad**  🔴

```js
const Example = ({}): React.ReactElement => {
   
    return (
    <View style ={{backgroundColor: 'red'}}>
    </View>
  );
}
```

**Good**   ✅

```js
const Example = ({}): React.ReactElement => {
  return <View style={styles.root}></View>;
};

const styles = StyleSheet.create({
  root: { backgroundColor: 'red' },
});

```

### 4. Don't destructuring big props

When you have a lot of props to pass to a single component, don't destructuring

**Bad**  🔴

```js
const Card = ({
  width,
  height,
  isLast,
  paddingHorizontal,
  availability,
  distanceLabel,
  hoursLabel,
  storeName,
  isSelected,
  pinLetter,
  futureLabel,
  isOpen,
  themeMode,
  callButton,
  mapButton,
  storeDetailButton,
  accessibilityLabelForIndex,
  label,
  futureStoreStatus,
  openLabel,
  closedLabel
}: CardProps): React.ReactElement => {
  
  return (
    <View style={[{ paddingHorizontal, height }, isLast ? { width: SCREEN_WIDTH } : { width }]}>
    </View>
  );
};
```

**Good**   ✅

```js
const Card = (props: CardProps): React.ReactElement => {
  
  return (
    <View style={[{ paddingHorizontal, height }, isLast ? { width: SCREEN_WIDTH } : { width }]}>
    </View>
  );
};

```

### 5. Don't create sub logic functions inside a component
Components need to be clean, and include only minimal and important stuff inside, like a tiny function of 'onPress' on something, all the other functions with logic or for rendering some view need to be outside the component (logic inside 'utils' and views inside 'components' folder).


## Hooks


### 6. Functional Components over Class Components

React introduced the concept of [Hooks](https://reactjs.org/docs/hooks-intro.html) with version 16.8. React Hooks enable us to use state, lifecycle methods and other React features within a functional component. Previously, these were available only within class components.

For benfits read [here](https://reactjs.org/docs/hooks-intro.html#motivation)

### 7. Don't use multiple useState consts

It makes the code longer and you need to do multiple set_nameOfTheState whenever you need a change. 

**A better solution is to split the state into multiple state variables based on which values tend to change together.**

**Bad**  🔴

```js

export const Card = (props) => {
    const [city, setCity] = useState<string>('');
    const [zipCode, setZipCode] = useState<string>('');
    const [address, setAddress] = useState<string>('');
    const [location, setLocation] = useState<string>('');
    const [house, setHouse] = useState<string>('');
    const [firstName, setFirstName] = useState<string>('');
    const [lastName, setLastName] = useState<string>('');
    const [age, setAge] = useState<string>('');
    const [birth, setBirth] = useState<string>('');
    const [gender, setGender] = useState<string>('');
    const [country, setCountry] = useState<string>('');
    const [state, setState] = useState<string>('');
    const [phone, setPhone] = useState<string>('');
    const [email, setEmail] = useState<string>('');
    const [motherName, setMotherName] = useState<string>('');
    const [fatherName, setFatherName] = useState<string>('');
    const [grandpaName, setGrandpaName] = useState<string>('');
    const [sisterName, setSisterName] = useState<string>('');

    return (
        <View/>
    );
};

```

**Good**   ✅

```js

export const Card = (props) => {
   const [location, setLocation] = useState({ city: 0, zipCode: 0, address: 100, gps: 100,house:1 });
   const [user, setUser] = useState({ firstName: 'fd', lastName: 'ds', age: 10, birth: 
   '10.2.12',gender:1,country:'ds',state:'ds',phone:'05',email:'da' })
   const [family, setFamily] = useState({ motherName: 'ds', fatherName: 'a', grandpaName: 'a', sisterName: 'd',house:1 });

    return (
        <View/>
    );
};

```

Support [Link](https://reactjs.org/docs/hooks-faq.html#should-i-use-one-or-many-state-variables)

### 8. Redux with hooks
React Redux now offers a set of hook APIs as an alternative to the existing connect() Higher Order Component. These APIs allow you to subscribe to the Redux store and dispatch actions, without having to wrap your components in connect().

These hooks were first added in v7.1.0.

**Use:**

**useSelector() instead mapStateToProps**

**useDispatch() instead mapdispatchtoprops**

For more information: [Redux Hooks](https://react-redux.js.org/api/hooks#usedispatch)




  
 



