<template>
  <div>
    <LazyHydrationMyComponent :hydrate-after="5000" />
<ClientOnly >
  
      <draggable v-model="list" tag="ol" group="people">
      <template #item="{element: item}">
        <li>{{ item }}</li>
      </template>
    </draggable>
<draggable v-model="list2" tag="ol" group="people">
      <template #item="{element: item}">
        <li>{{ item }}</li>
      </template>
    </draggable> </ClientOnly>
 {{ list }}
<div @drop="onDrop($event, 1)" class="drop1" @dragenter.prevent @dragover.prevent>
     <div v-for="item in getList(1)" :key="item.id" draggable="true" @dragstart="startDrag($event, item)">
    {{ item.title }}
 </div>
 </div>
<div @drop="onDrop($event, 2)" class="drop2" @dragenter.prevent @dragover.prevent>
 <div v-for="item in getList(2)" :key="item.id" @dragstart="startDrag($event, item)" draggable="true">
    {{ item.title }}
 </div>
</div>
    <VeeForm>
        <VeeField name="field" :rules="isRequired" />
        <VeeErrorMessage name="field" />
        <button>Submit</button>
    </VeeForm>
    {{ values }}
  </div>
</template>

<script lang="ts" setup>
import draggable from 'vuedraggable';
const list = ref([
  'First item',
  'Second item',
  'Third item'
])
function isRequired(value) {
  if (value && value.trim()) {
    return true;
  }
  return 'This is required';
}
const values = useForm()
const list2 = ref([
    'hello', 'bye'
])
const items = ref([
    {id:0, title: 'Item A', list:1},
    {id:1, title: 'Item B', list:1},
    {id:2, title: 'Item C', list:2},
])
const getList = (list: number) => {
    return items.value.filter(item => item.list == list)
}
const startDrag = (event, item) => {
    event.dataTransfer.dropEffect = 'move';
    event.dataTransfer.effectAllowed = 'move';
    event.dataTransfer.setData('itemId', item.id);

}
const onDrop = (event, list) => {
    const itemId = event.dataTransfer.getData('itemId')
    console.log(itemId)
    const item = items.value.find(item => item.id == itemId)
    item.list = list
}
const LazyHydrationMyComponent = defineLazyHydrationComponent('time', () => import('./components/Test.vue'))
</script>

<style scoped>
.drop1 {
    background-color: bisque;
    height: 50px;
    width: 100%;
}
.drop2 {
    background-color: blueviolet;
        height: 50px;
    width: 100%;
}
</style>