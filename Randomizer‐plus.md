## functionalities

### - randomAge();
```
    // Generate a random age
    const age = randomAge(); // Generates a random age regardless of min and max age.
    console.log(age);

    // Generate randomly ages with minimum age.
    const age = randomAge({ min: 20 });
    console.log(age);

    // Generate randomly ages with maximum age.
    const age = randomAge({ max: 20 });
    console.log(age);

    // Generate random ages in rang of min and max ages.
    const age = randomAge({ min: 18, max: 55 });
    console.log(age);
```

### - randomCity();
```
    // Generate a random city. In the next releases, we will add cities from other countries (from South America, Europe, Africa, Asia, Australia).
    const city = randomCity();
    console.log(city);
```

### - randomColor();
```
    // Generates a random color in HEX format.
    const color = randomColor();
    console.log(color);
```

### - randomDayOfWeek();
```
    // Generates a random day of week.
    const day = randomDayOfWeek();
    console.log(day);
```

### - randomDice();
```
    // Generates a random dice number.
    const dice = randomDice();
    console.log(dice);
```

### - randomLastName();
```
    // Generate a random LastName
    const lastName = randomLastName();
    console.log(lastName);
```

### - randomName();
```
    // Generate a random name
    const name = randomName(); // Generates a random name regardless of gender
    console.log(name);

    // Generate a random male name
    const maleName = randomName({ gender: 'male' });
    console.log(maleName);

    // Generate a random female name
    const femaleName = randomName({ gender: 'female' });
    console.log(femaleName);
```

### - randomString();
```
    // Generates a random string with optional parameters for length and character types.
    // Default values: { length = 20, withSpec = false, withNum = false, withDash = false }
    // You can combine multiple parameter and build you desired combination.

    const string = randomString();
    console.log(string);

    // Generate a random string with custom length
    const string = randomString({ length: number });
    console.log(string);

    // Generate a random string with special characters and number
    const string = randomString({ withSpec: true, withNum: true });
    console.log(string);

    // Generate a random string, separated with dash after each 4th character
    const string = randomString({ withDash: true });
    console.log(string);
```

### - randomUser();
```
    // Generates a random user with random properties.

    {
        id: randomString({ withDash: true }),
        name: randomName(),
        lastName: randomLastName(),
        city: randomCity(),
        age: randomAge({ min: 18, max: 55 }),
        luckyNumber: randomDice(),
    }

    const user = randomUser();
    console.log(user);
```

### - randomYear();
```
    // Generates a random year within a specified range, defaulting to 1900 and the current year.

    const year = randomYear();
    console.log(year);

    // The minimum year from which the random year is generated.
    const year = randomYear({ minYear: 750 });
    console.log(year);
```