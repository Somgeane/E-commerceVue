<script lang="ts">
import type { Product } from "../models/Product";

export default {
  props: {
    product: {
      type: Object as () => Product,
      required: true
    }
  },
  emits: ["add-to-cart"]
};
</script>

<template>
  <div style="border:1px solid #ccc; padding:10px; margin:10px;">
    <h3>{{ product.name }}</h3>
    <p>Categoria: {{ product.category.title }}</p>
    <p>Preço: R$ {{ product.price }}</p>

    <button @click="$emit('add-to-cart', product)">
      Adicionar
    </button>
  </div>
</template>