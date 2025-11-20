<template>
  <aside class="rounded-3xl border border-gray-200 bg-white p-6 shadow-sm lg:sticky lg:top-12">
    <div class="flex items-center justify-between">
      <div>
        <p class="text-xs font-semibold uppercase tracking-[0.3em] text-gray-500">Cart</p>
        <h3 class="mt-1 text-xl font-semibold text-gray-900">{{ cartItems.length > 0 ? 'Cart' : 'Add to cart' }}</h3>
      </div>
      <span class="rounded-full bg-gray-100 px-3 py-1 text-sm font-semibold text-gray-700">{{ cartItems.length }} items</span>
    </div>

    <div v-if="cartItems.length > 0">
      <div class="mt-6 space-y-4">
        <div
          v-for="cartItem in cartItems"
          :key="cartItem.id"
          class="flex items-center gap-3 rounded-2xl border border-gray-100 p-3"
        >
          <div>
            <img :src="cartItem.image" :alt="cartItem.name" class="h-12 w-12 rounded-xl" />
          </div>
          <div class="flex-1">
            <p class="text-sm font-semibold text-gray-900">{{ cartItem.name }}</p>
            <p class="text-xs text-gray-500">Qty {{ cartItem.qty }} · THB {{ cartItem.price }}</p>
          </div>
          <div class="flex items-center gap-2">
            <button
              class="flex h-7 w-7 items-center justify-center rounded-full border border-gray-200 text-xs font-semibold text-gray-700 transition hover:border-gray-300 hover:text-gray-900 cursor-pointer"
              @click="$emit('decrease', cartItem)"
            >
              −
            </button>
            <button
              class="flex h-7 w-7 items-center justify-center rounded-full border border-gray-200 text-xs font-semibold text-gray-700 transition hover:border-gray-300 hover:text-gray-900 cursor-pointer"
              @click="$emit('increase', cartItem)"
            >
              +
            </button>
          </div>
        </div>
      </div>
    </div>
    <div class="flex justify-center items-center h-[30%]" v-else>
      <p class="text-center text-gray-500 font-bold text-2xl">No items in cart</p>
    </div>

    <div class="mt-6 space-y-2 text-sm text-gray-600">
      <div class="flex justify-between">
        <span>Subtotal</span>
        <span class="font-semibold text-gray-900">THB {{ subtotal }}</span>
      </div>
      <div class="flex justify-between">
        <span>Tax</span>
        <span>{{ tax * 100 }}%</span>
      </div>
    </div>

    <div class="mt-6 flex items-center justify-between rounded-2xl bg-gray-900 px-4 py-3 text-white">
      <div>
        <p class="text-xs uppercase tracking-[0.2em] text-gray-300">Total</p>
        <p class="text-2xl font-semibold">THB {{ total }}</p>
      </div>
      <button
        class="rounded-full bg-white/10 px-5 py-2 text-sm font-semibold text-white transition hover:bg-white/20 disabled:opacity-40 disabled:cursor-not-allowed"
        @click="$emit('checkout')"
        :disabled="cartItems.length === 0"
      >
        Checkout
      </button>
    </div>
  </aside>
</template>

<script>
export default {
  props: {
    cartItems: {
      type: Array,
      required: true
    },
    subtotal: {
      type: Number,
      required: true
    },
    tax: {
      type: Number,
      required: true
    },
    total: {
      type: Number,
      required: true
    }
  }
};
</script>
