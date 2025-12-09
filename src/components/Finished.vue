<template>
    <div class="finished">
        <div>已完成</div>
            <ul class="finished-list" v-for="item in finishedList" :key="item.id">
                <li>
                    <div>
                        <input type="checkbox" @change="changePosition1(item.id)" checked>
                        <span>{{ item.name }}</span>
                        <button @click="delToDo1(item.id)">删除</button>
                    </div>
                </li>
            </ul>
    </div>
</template>

<script lang="js" setup>
    import { defineProps,defineEmits } from 'vue';
    const props=defineProps(['finishedList'])
    const emit=defineEmits(['delToDo1','changePosition1'])
    const delToDo1=(id)=>{
        console.log("unfinished-deltodo1-id:",id)
        emit("delToDo1",id)
    }
    const changePosition1=(id)=>{
        emit("changePosition1",id)
    }
</script>

<style scoped>
    .finished{
        border-bottom:2px dotted #B7C9C9

    }
    li{
        position:relative;
        list-style: none;
        border:2px solid #1C74A0;
        margin:5px 10px;
    }
    li button{
        position: absolute;
        right:5px;

    }
    li input{
        margin-left:5px;
    }
    .finished >div{
        color:#1C70A0;
        font-size:26px;
        font-weight: 700;
        margin:250px 0 0 210px;
    }
</style>