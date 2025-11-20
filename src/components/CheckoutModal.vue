<template>
  <div class="fixed inset-0 z-50 flex items-center justify-center bg-black/40 px-4 py-8">
    <div class="w-full max-w-md rounded-3xl bg-white p-8 shadow-2xl">
      <div class="flex items-start justify-between">
        <div>
          <p class="text-xs font-semibold uppercase tracking-[0.3em] text-gray-500">Checkout</p>
          <h3 class="mt-2 text-2xl font-semibold text-gray-900">Order summary</h3>
        </div>
        <button
          class="rounded-full border border-gray-200 p-2 text-gray-500 transition hover:border-gray-300 hover:text-gray-900"
          @click="$emit('close')"
        >
          ✕
        </button>
      </div>

      <div class="mt-6 space-y-4 max-h-60 overflow-y-auto pr-2">
        <div
          v-for="item in cartItems"
          :key="item.id"
          class="flex items-center gap-4 rounded-2xl border border-gray-100 p-3"
        >
          <img :src="item.image" :alt="item.name" class="h-14 w-14 rounded-2xl object-cover" />
          <div class="flex-1 text-sm">
            <p class="font-semibold text-gray-900">{{ item.name }}</p>
            <p class="text-gray-500">Qty {{ item.qty }} · THB {{ item.price }}</p>
          </div>
        </div>
      </div>

      <div class="mt-6 space-y-2 text-sm text-gray-600">
        <div class="flex justify-between">
          <span>Subtotal</span>
          <span class="font-semibold text-gray-900">THB {{ subtotal }}</span>
        </div>
        <div class="flex justify-between">
          <span>Tax ({{ tax * 100 }}%)</span>
          <span>THB {{ (subtotal * tax).toFixed(2) }}</span>
        </div>
        <div class="flex justify-between text-base font-semibold text-gray-900">
          <span>Total</span>
          <span>THB {{ total }}</span>
        </div>
      </div>

      <button
        class="mt-6 w-full rounded-full bg-gray-900 px-6 py-3 text-sm font-semibold text-white transition hover:bg-gray-800"
        @click="$emit('confirm')"
      >
        Confirm payment
      </button>
    </div>
  </div>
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

