<template>
    <div class="bigbox ">
        <Header @addToDo="addToDo"></Header>
        <Unfinished :unfinishedList="unfinishedList"  @delToDo2="delToDo2" @changePosition2="changePosition2"></Unfinished>
        <Finished :finishedList="finishedList" @delToDo1="delToDo1" @changePosition1="changePosition1"></Finished>
    </div>
</template> 

<script setup>
    import { reactive, ref } from 'vue';
    import Finished from './components/Finished.vue';
    import Unfinished from './components/Unfinished.vue';
    import Header from './components/Header.vue';
    let finishedList=ref([])
    let unfinishedList=ref([])
    let interValue=ref("")
    const addToDo=(name)=>{
        unfinishedList.value.push({id:Math.random()*1000,name:name,isDone:false})
    }
    const delToDo2=(id)=>{
        unfinishedList.value=unfinishedList.value.filter(item=>item.id!==id)
    }
    const delToDo1=(id)=>{
        finishedList.value=finishedList.value.filter(item=>item.id!==id)
    }
    const changePosition2=(id)=>{
        interValue.value=unfinishedList.value.filter(item=>item.id===id)
        unfinishedList.value=unfinishedList.value.filter(item=>item.id!==id)
        finishedList.value.push(interValue.value[0])
    }
    const changePosition1=(id)=>{
        interValue.value=finishedList.value.filter(item=>item.id===id)
        finishedList.value=finishedList.value.filter(item=>item.id!==id)
        unfinishedList.value.push(interValue.value[0])
    }
</script>


<style scoped>
    .bigbox{
        width:500px;
        height:650px;
        background-color: #FDFFFD;
        margin: 50px auto;
        border:3px solid #217CBF;
    }
    li{
        list-style: none;
    }
</style>
