## Why ZeUnit
At the heart of ZeUnit sits a simple principle, functional programing is cleaner.  Your function should have all the necessary dependencies and it should return a consistent results.  Taking this "pure" function approach to testing allows some interesting windfall effects that can super charge your testing experience.

- Returning a result: Labeling the test function with resulting type as defined in the table bellow allows you to manage expressly define the timeline of your test(s).  

|  Test Results   | **One**          |  **Many**               |
| --------------- | ---------------- | ----------------------- |
| **Now**         | `ZeResult`       | `IEnumerable<ZeResult>` |
| **Later**       | `Task<ZeResult>` | `IObservable<ZeResult>` |

- Custom test activation.
- Test middleware

## From Zero to ZeHero!!!

### ZeUnit Basics
* [Quick Start Guide](https://github.com/SergeiGolos/ZeUnit/wiki/Quick-Start-Guide)
* [Testing a Calculator](https://github.com/SergeiGolos/ZeUnit/wiki/Testing-A-Calculator)
* [Existing Method Composition](https://github.com/SergeiGolos/ZeUnit/wiki/Existing-Method-Composition)
* [Existing Class Composition](https://github.com/SergeiGolos/ZeUnit/wiki/Existing-Class-Composition)

* [Integration Testing and Test Lifecycles](https://github.com/SergeiGolos/ZeUnit/wiki/Testing-A-Calculator)
* [Integration Testing and Report Generation](https://github.com/SergeiGolos/ZeUnit/wiki/Testing-A-Calculator)
* [Existing Report Writers](https://github.com/SergeiGolos/ZeUnit/wiki/Existing-Report-Writers)

### ZeUnit Modules
* [Lamar Dependency Injection](https://github.com/SergeiGolos/ZeUnit/wiki/Lamar-Dependency-Injection)

* [Behavior Testing](https://github.com/SergeiGolos/ZeUnit/wiki/Behavior Testing)

### ZeUnit Customization 
* [Don't Just Use, Make it Your Own](https://github.com/SergeiGolos/ZeUnit/wiki/Don't-Just-Use,-Make-it-Your-Own)

* [Custom Method Composition](https://github.com/SergeiGolos/ZeUnit/wiki/Custom-Method-Composition)
* [Custom Class Composition](https://github.com/SergeiGolos/ZeUnit/wiki/Custom-Class-Composition)
* [Custom Report Writers](https://github.com/SergeiGolos/ZeUnit/wiki/Custom-Report-Writers)
