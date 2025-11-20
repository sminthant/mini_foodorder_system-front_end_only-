<template>
  <article v-for="product in products" :key="product.id"
    class="rounded-3xl border border-gray-200 bg-white p-5 shadow-sm transition hover:-translate-y-1 hover:shadow-lg">
    <div class="relative overflow-hidden rounded-2xl bg-linear-to-br from-emerald-200 via-slate-50 to-indigo-100 p-6">
      <div class="absolute inset-0 opacity-10">
        <div class="h-full w-full bg-[radial-gradient(circle_at_top,rgba(79,70,229,0.4),transparent_50%)]"></div>
      </div>
      <h3 class="relative mt-3 text-2xl font-semibold text-gray-900">{{ product.name }}</h3>
      <p class="relative mt-2 text-sm text-gray-600">{{ product.category }}</p>
      <img class="relative mt-4 h-40 w-full rounded-2xl object-cover shadow-inner" alt="Reusable coffee kit"
        :src="product.image" />
      <div class="relative mt-5 flex items-center justify-between text-sm font-semibold text-gray-900">
        <span>THB {{ product.price }}</span>
        <button v-if="!product.isAddtoCart" @click="addProductToCart(product)" class="rounded-full bg-gray-900 px-4 py-2 text-white">
          {{ product.isAddtoCart ? 'Added' : 'Add' }}
        </button>
        <button v-else @click="removeProductFromCart(product)" class="rounded-full bg-gray-900 px-4 py-2 text-white">
          Remove
        </button>
      </div>
    </div>
  </article>
</template>

<script>

export default {
  props: ['products'],
  methods: {
    addProductToCart(product) {
      this.$emit('add-to-cart', product);
    },
    removeProductFromCart(product) {
      this.$emit('remove-from-cart', product);
    }
  }
}
</script>