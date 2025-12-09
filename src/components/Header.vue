<template>
    <div class="header">
        <div class="title">ToDoList</div>
        <input type="text" placeholder=" do something!!" v-model="inputValue">
        <button class="add" @click="addToDo">添加</button>
    </div>

</template>

<script lang="js" setup>
    import { defineEmits } from 'vue';
    import {ref} from 'vue'
    const inputValue=ref("")
    //ref帮你包了个对象，value是里面的值，不能把整个响应式置空，否则会丢失响应式
    const emit=defineEmits(["addToDo"])
    const addToDo=()=>{
        emit("addToDo",inputValue.value)
        //是把inputValue这个响应式传进去，还是把这个value传进去？
        inputValue.value=""
    }
</script>
<style scoped>
    .header{
        display: flex;
        font-weight: 1000;
        color:#1C70A0;
        font-size:37px;
        border-bottom:5px dashed #B7C9C9
    }
    .header input{
        border:2px solid #B7C9C9;
        margin:11px 12px 0 10px;
        height:33px;
        width:250px;
    }
    .header button{
        margin-top: 11px;
        width:50px;
        height:37px;
    }
    input::placeholder{
        font-size:16px;
        font-style:italic;
        font-weight: bold;
    }

</style>