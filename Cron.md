# Cron

The Timed Action framework includes a own kind of Cron expression library.
The Cron class inherits by the I_ExecutionTimer interface.

## Cron Format

### The Cron Format is a string that contains 6 to 7 part.

```Text
 ┌───────────────────────── 1) seconds [optional]
 │ ┌─────────────────────── 2) minutes
 │ │ ┌───────────────────── 3) hours
 │ │ │ ┌─────────────────── 4) day of the month
 │ │ │ │ ┌───────────────── 5) month
 │ │ │ │ │ ┌─────────────── 6) day of the week
 │ │ │ │ │ │ ┌───────────── 7) year
 │ │ │ │ │ │ │
 │ │ │ │ │ │ │
 * * * * * * *
```

### Possible values

- [Special characters](#Special-characters)

### The Parts

- [Seconds](#Seconds)
- [Minutes](#Minutes)
- [Hours](#Hours)
- [Day of the month](#Day-of-the-month)
- [Month](#Month)
- [Day of the week](#Day-of-the-week)
- [Year](#Year)

### Special Characters

- `*` means all possible values.
- `,` means a list of values.
- `-` means a range of values.
- `/` means a step of values.

> Example:
>
> `2,5,7` means `2`, `5` and `7`.
>
> `2-5` means `2`, `3`, `4` and `5`.
>
> `*/2` means every 2 values. (`0`, `2`, `4`, ...)

### Seconds

- The seconds part is optional.
- If you don't specify the seconds part, the default value is `0`.
- The seconds part is a number between `0` and `59`, `59` is included.
- ATTENTION: If you use this part, you must accept more expensive costs.

### Minutes

- The minutes part is a number between `0` and `59`, `59` is included.

### Hours

- The hours part is a number between `0` and `23`.

### Day of the Month

- **The value `0` is invalid.**
- The day of the month part is a number between `1` and `31`, `31` is included.
- Leap years are taken into account.
- If the day of the month is greater than the number of days in the month (like February), the cron will not be executed.

### Month

- **The value `0` is invalid.**
- The month part is a number between `1` and `12`, `12` is included.

### Day of the Week

- The day of the week part is a number between `0` and `6`.
- from `0` (is Sunday) to `6` (is Saturday).
- `7` will be also interpreted as Sunday.
- you can also use `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, `SUN` as values.(case insensitive.)

### Year

- The year part is a number between `1970` and `2099`.
- If you don't specify the year part, the default value is the current year at the **instantiation** time.

## Working with Cron... _can be easy_

- For basic knowlage about the requiered Cron Format you can read the [Cron Format](Cron_Format.md) of this Library for more information.

### Initialization

#### Use designated initializers for complex cron expressions

```C++
    auto someCron = Cron({.second = "0",
                          .minute = "30",
                          .hour = "*/2",
                          .dayOfMonth = "15",
                          .month = "*/2",
                          .weekday = "*",
                          .year = "2023-2024"});
                          
    // instead of            
    // auto someCron = Cron("0 30 */2 1 3 * 2021-2023");
```

#### Or choose between this nice one-liners

```C++
    // Initialize a cron with a string
    auto cron = Cron("1 1 1 1 1 mon-fri 2021");

    /** Currently in process*/
    // String literals are also supported
    auto cron = "1 1 1 1 1 mon-fri 2021"_cron;
```

#### Or few pre-built formats

```C++
    const auto every_minute = CronExpression::everyMinute();
    const auto every_five_minutes = CronExpression::everyFiveMinutes();
    const auto every_ten_minutes = CronExpression::everyTenMinutes();
    
    const auto every_fifteen_minutes = CronExpression::everyFifteenMinutes();
    const auto every_thirty_minutes = CronExpression::everyThirtyMinutes();
    const auto every_hour = CronExpression::everyHour();
    
    const auto every_second_hour = CronExpression::everyTwoHours();
    const auto every_day = CronExpression::everyDay();
    const auto every_second_day = CronExpression::everyTwoDays();
    
    const auto every_week = CronExpression::everyWeek();
    const auto every_month = CronExpression::everyMonth();
    
    // These are sheared pointers, for less memory usage.
```

### Operators overloading

> Note:
> <br/>The `>>` operator is overloaded to parse a cron string into a Cron object.
> <br/>The `<<` operator is overloaded to convert a Cron object into a cron string.

```C++
    // Basic cron format string
    auto rawCron = "1 1 1 1 1 mon-fri 2021";
    auto cron = Cron();
    
    // Parse a cron string into a Cron object
    rawCron >> cron; 
    
    // Convert a Cron object into a cron string
    std::cout << cron << std::endl;
    result: 1 1 1 1 1 mon-fri 2021
```

> ! Will be implemented in the future !
> <br/>
> Note: 
> <br/>The `==` operator is overloaded to compare the next execution times of two Cron objects.

```C++
    auto cron1 = Cron("1 1 1 1 1 mon-fri 2021");
    auto cron2 = Cron("1 1 1 1 1 mon-fri 2021");
    auto cron3 = Cron("1 1 1 1 1 mon-fri 2022");
    
    // Compare two Cron objects
    std::cout << (cron1 == cron2) << std::endl;
    // result: 1
    
    std::cout << (cron1 == cron3) << std::endl;
    // result: 0
```

> Note: 
> <br/>The `>`  and `<` operators are overloaded to compare the __next__ execution time.
> <br/>(smaller means next execution time is sooner)

```C++
    auto cron1 = Cron("1 1 1 1 1 mon-fri 2021");
    auto cron2 = Cron("1 1 1 1 1 mon-fri 2021");
    auto cron3 = Cron("1 1 1 1 1 mon-fri 2022");
    
    // Compare the next execution time of two Cron objects
    std::cout << (cron1 > cron2) << std::endl;
    // result: 0
    
    std::cout << (cron1 < cron3) << std::endl;
    // result: 1
```

```C++
    auto cron1 = Cron("1 1 1 1 1 mon-fri 2021");
    auto cron2 = Cron("1 1 1 1 1 mon-fri 2021");
    auto cron3 = Cron("1 1 1 1 1 mon-fri 2022");
    
    // Compare the next execution time
    std::cout << (cron1 > cron2) << std::endl;
    // result: 0
    
    std::cout << (cron1 < cron3) << std::endl;
    // result: 1
```

### Execution Time Generation

If the Cron expression represent a wider range of execution times, it will be generated the next 10 times.
If the generated times are executed, the next 10 times (or less if the full range ends) will be **reloaded** if it is needed.
The advantages of this methode are:
 - This can handel infinity cron expressions
 - Cron expressions with a very wide range of execution times
 - and takes care of less memory usage through smaller cache sizes
