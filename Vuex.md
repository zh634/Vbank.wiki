##  什么是vuex
Vuex 是一个专门为 vue.js 应用程序开发的状态（状态就是数据）管理模式，它采用集中式存储管理应用的状态。相当于把组件中的数据提升到一个全局

的地方，这个地方就是 Vuex 的 store(仓库)，由 Vuex 统一管理，

2.**如果某个组件需要这个数据，直接从 store 中获取。 如果要修改存在 Vuex 中的数据，需要在定义 store 时，定义修改这个数据的方法，这些方

法称为 mutation**

3.注意 mutation 中修改数据只能使用同步的方式，不能再异步的操作中更新数据；如果有异步就需要使用action；

action 也是更新数据的方式，action 不同于 mutation 的是 action 可以使用异步，但是更新数据仍然需要 commit 对应的 mutation；



