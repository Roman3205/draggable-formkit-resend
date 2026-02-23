<script setup>
import { ref, onMounted } from "vue"
import autoAnimate from "@formkit/auto-animate"

const dropdown = ref() // we need a DOM node
const show = ref(false)

onMounted(() => {
  autoAnimate(dropdown.value) // thats it!
})

const items = ref(["😏","😐","😑","😒","😕"])
function removeItem(toRemove) {
  items.value = items.value.filter((item) => item !== toRemove)
}

import { useAutoAnimate } from '@formkit/auto-animate/vue'

const items1 = ref(["React", "Vue", "Svelte", "Angular"])

function sortAsc() {
  items1.value.sort()
}
function sortDesc() {
  items1.value.sort().reverse()
}

const [parent] = useAutoAnimate()
</script>

<template>
<div>
<form action="" @submit.prevent>
    <input type="text" name="" id="">
  <button type="submit">submit</button>
</form>
      <div ref="dropdown" class="dropdown">
    <strong class="dropdown-label" @click="show = !show">
      Click me to open!
    </strong>
    <p class="dropdown-content" v-if="show">Lorum ipsum...</p>
  </div>
  <h5>Click emojis to remove them.</h5>
  <ul v-auto-animate>
    <li
      v-for="item in items"
      :key="item"
      @click="removeItem(item)"
    >
      {{ item }}
    </li>
  </ul>
  <div>
    <div>
    <button @click="sortAsc">Sort A-Z ↑</button>
    <button @click="sortDesc">Sort Z-A ↓</button>
  </div>
  <ul v-auto-animate>
    <li
      v-for="item in items1"
      :key="item"
    >
      {{ item }}
    </li>
  </ul>
  </div>
</div>
</template>