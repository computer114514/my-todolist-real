<template>
    <div class="unfinished">
        <div>未完成</div>
            <ul class="unfinished-list" v-for="item in unfinishedList" :key="item.id">
                <li>
                    <div>
                        <input type="checkbox" @change="changePosition2(item.id)">
                        <span>{{ item.name }}</span>
                        <button @click="delToDo2(item.id)">删除</button>
                    </div>
                </li>
            </ul>
    </div>
</template>

<script lang="js" setup>
    import { defineProps,defineEmits } from 'vue';
    const props=defineProps(['unfinishedList'])
    const emit=defineEmits(['delToDo2','changePosition2'])
    const delToDo2=(id)=>{
        console.log("unfinished-deltodo2-id:",id)
        emit("delToDo2",id)
    }
    const changePosition2=(id)=>{
        emit("changePosition2",id)
    }
</script>

<style scoped>
    .unfinished{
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
    .unfinished >div{
        color:#1C70A0;
        font-size:26px;
        font-weight: 700;
        margin:0 0 0 210px;
    }
</style>