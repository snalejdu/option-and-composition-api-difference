<template>
  <div>
    <h1>Combined Counter Example</h1>
    
    <!-- Options API Counter -->
    <section style="margin-bottom: 2rem; border: 1px solid #ccc; padding: 1rem;">
      <h2>Options API Counter</h2>
      <p>Count: {{ optionsCount }}</p>
      <button @click="incrementOptions">Increment</button>
      <button @click="decrementOptions">Decrement</button>
    </section>

    <!-- Composition API Counter -->
    <section style="border: 1px solid #ccc; padding: 1rem;">
      <h2>Composition API Counter</h2>
      <p>Count: {{ compositionCount }}</p>
      <button @click="incrementComposition">Increment</button>
      <button @click="decrementComposition">Decrement</button>
    </section>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'CombinedCounter',

  // Options API part
  data() {
    return {
      optionsCount: 0,
    };
  },
  methods: {
    incrementOptions() {
      this.optionsCount++;
    },
    decrementOptions() {
      this.optionsCount--;
    },
  },

  // Composition API part
  setup() {
    const compositionCount = ref(0);

    const incrementComposition = () => {
      compositionCount.value++;
    };

    const decrementComposition = () => {
      compositionCount.value--;
    };

    return {
      compositionCount,
      incrementComposition,
      decrementComposition,
    };
  },
};
</script>

<style scoped>
button {
  margin-right: 0.5rem;
  margin-top: 0.5rem;
}
section {
  max-width: 300px;
}
</style>
