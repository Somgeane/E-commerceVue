<script lang="ts">
import ProductCard from "./components/ProductCard.vue";
import type { Product } from "./models/Product";
import { Cart } from "./models/Cart";

export default {
  components: {
    ProductCard
  },

  data() {
    return {
      cart: new Cart(),

      products: [
        {
          id: 1,
          name: "Camiseta",
          price: 50,
          category: { id: 1, title: "Roupas" }
        },
        {
          id: 2,
          name: "Calça",
          price: 120,
          category: { id: 1, title: "Roupas" }
        }
      ] as Product[]
    };
  },

  methods: {
    addToCart(product: Product) {
      this.cart.addItem(product);
    }
  }
};
</script>

<template>
  <h1>🛒 E-commerce</h1>

  <div>
    <ProductCard
      v-for="product in products"
      :key="product.id"
      :product="product"
      @add-to-cart="addToCart"
    />
  </div>

  <div style="margin-top:20px;">
    <h2>Carrinho</h2>

    <p>Total de itens: {{ cart.getTotalItems() }}</p>
    <p>Preço final: R$ {{ cart.getFinalPrice() }}</p>

    <ul>
      <li v-for="item in cart.items" :key="item.product.id">
        {{ item.product.name }} x {{ item.quantity }}
      </li>
    </ul>
  </div>
</template>