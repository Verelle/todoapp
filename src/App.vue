<script setup lang="ts">
import { ref } from 'vue';
let list = ref(["吃饭","睡觉","打豆豆"])

</script>

<template>
<div class="todo-app">
    <div class="title">Vera's Todo App</div>
    <div class="todo-form">
        <input  class="todo-input" type="text" placeholder="add a todo"><!--vue中v-model是双向绑定-->
        <div  class="todo-button">add todo</div>
    </div><!--vue中监听事件用@即可。@click="add"：监听到点击该按钮时，执行“add”函数-->
<div class="item">
    <input type="checkbox">
    <span class="name">吃饭</span><!--span:默认横着排-->
    <div class="del">del</div>
</div>
</div>

</template>

<style scoped>
.todo-app {
        width:98%;
        height: 500px;
        background-color: #ffff;
        border-radius: 5px;
        margin-top: 40px;
        margin-left: 1%;
        padding-top: 30px; /*此处有一个margin塌陷和一个盒模型的问题 -->*/
        box-sizing: border-box;
    }
    .title {
        font-size: 30px;
        font-weight: 1000px;
        margin-top: 40px;
        text-align: center;

    }
    .todo-form {
        display: flex;/*让盒子里面的东西横着排（没有的时候一般竖着排）*/
        margin-top: 20px;
        margin-left: 30px;
    }
    .todo-input {
        border: 1px solid #dfe1e5;/*该参数介绍这三个属性：粗细，类型，颜色*/
        outline: none;
        width: 60%;
        height: 50px;
        border-radius: 20px 0 0 20px;/*按顺时针方向统计四个角*/
        padding-left:15px ;
        margin-bottom: 20px;
        
    }
    .todo-button {
        width: 100px;
        height: 52px;
        border-radius: 0 20px 20px 0;
        text-align: center;
        background: linear-gradient(to right, rgb(113,65,168), rgba(44,114,251,1));
        color: #ffff;
        line-height: 52px;
        cursor: pointer;
        user-select: none;
    }
.item {
    display: flex;
    align-items: center;
    justify-content: space-between;/*让上级盒子中的元素平分其中空间*/
    box-sizing: border-box;
    width: 80%;
    height: 50px;
    margin: 8px auto;/*第一个值代表上和下，第二个为左右 auto：左右自动适应；若写四个值，则按顺时针统计*/
    padding: 16px;
    border-radius: 20px;
    box-shadow: rgba(149,157,165,0.2) 0 8px 20px;
}
.del {
    color: red;
}
.completed {
    text-decoration: line-through;/*在所有字上面划一根线*/
    opacity: 0.4;;/*透明度*/
}
</style>
