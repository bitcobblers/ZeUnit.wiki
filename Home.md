## Why ZeUnit
At the heart of ZeUnit sits a simple principle, functional programing is cleaner.  Your function should have all the necessary dependencies and it should return a consistent results.  Taking this "pure" function approach to testing allows some interesting windfall effects that can super charge your testing experience.

- Returning a result: Labeling the test function with resulting type as defined in the table bellow allows you to manage expressly define the timeline of your test(s).  

|             | One              |  Many                   | 
| ----------- | ---------------- | ----------------------- |
| Now         | `ZeResult`       | `IEnumerable<ZeResult>` |
| Later       | `Task<ZeResult>` | `IObservable<ZeResult>` |

- Custom test activation.
- Test middleware

## From Zero to ZeHero!!!

### ZeUnit Basics
* [Your First Test](https://github.com/SergeiGolos/ZeUnit/wiki/Your-First-Test)
* [Testing the calculator]
* [Existing Method Composition]
* [Existing Class Composition]
* [Existing Report Writers]

* [Integration Testing and Test Lifecycles]
* [Integration Testing and Report Generation]

### ZeUnit Modules
* [Lamar Dependency Injection]
* [Behavior Testing]

### ZeUnit Customization 
* [Don't Just Use, Make it Your Own](https://github.com/SergeiGolos/ZeUnit/wiki/Don't-Just-Use,-Make-it-Your-Own)
* [Custom Method Composition](https://github.com/SergeiGolos/ZeUnit/wiki/Method-Composition-for-Test-Data)
* [Custom Class Composition](https://github.com/SergeiGolos/ZeUnit/wiki/Class-Composition-and-Systems-at-Test)
* [Custom Report Writers](https://github.com/SergeiGolos/ZeUnit/wiki/Class-Composition-and-Systems-at-Test)
