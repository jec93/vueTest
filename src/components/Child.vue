<script setup>
//부모 컴포넌트가 자식에게 내려준 데이터를 선언하는 함수
const props = defineProps(['modelValue'])
//이 컴포넌트가 “이런 이벤트를 외부로 보낼 수 있다”고 선언
const emit = defineEmits(['update:modelValue'])
</script>
<template>
<button @click="emit('update:modelValue', modelValue +
1)">
+1
</button>
<p>자식에서 받은 값: {{ modelValue }}</p>
</template>
