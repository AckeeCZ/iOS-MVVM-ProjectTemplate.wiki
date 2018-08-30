We use flow coordinators and can't imagine our apps without that anymore 🙌

Dozens of articles were written about flow coordinators in last few years, so we're not going to explain it here again. If you haven't heard anything about flow coordinators (or flow controllers, routers or however people call it) we recommend following articles:

Krzysztof Zabłocki - [Improve your iOS Architecture with FlowControllers](http://merowing.info/2016/01/improve-your-ios-architecture-with-flowcontrollers/)

Soroush Khanlou - [Back Buttons and Coordinators](http://khanlou.com/2017/05/back-buttons-and-coordinators/)

Ian MacCallum - [Coordinators, Routers, and Back Buttons](https://hackernoon.com/coordinators-routers-and-back-buttons-c58b021b32a)

### Our implementation

Thanks to inspiration from articles mentioned above and our own experience we created flow coordinators system that optimally fits our needs.

We prepared base `FlowCoordinator` class, which every new coordinator must be inherited from. This base class is responsible for handling child coordinators and cleanup after flow is stopped. Check the source code for more details, it's part of [ACKategories](https://github.com/AckeeCZ/ACKategories), so we can manage it easily.

---

Continue to [[Assets and localization]] ➡️
