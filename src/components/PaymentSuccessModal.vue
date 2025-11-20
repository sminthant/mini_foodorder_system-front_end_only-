<template>
  <div class="fixed inset-0 z-50 flex items-center justify-center bg-black/40 px-4 py-8">
    <div class="w-full max-w-md rounded-3xl bg-white p-10 text-center shadow-2xl">
      <div class="mx-auto flex h-16 w-16 items-center justify-center rounded-full bg-emerald-100 text-emerald-600 text-3xl">
        ✓
      </div>
      <h3 class="mt-6 text-2xl font-semibold text-gray-900">Payment confirmed</h3>
      <p class="mt-2 text-sm text-gray-500">
        Thanks for completing the payment. Your eco-friendly goodies are being prepared for delivery.
      </p>

      <div class="mt-8 rounded-2xl border border-gray-100 bg-gray-50 p-4 text-left text-sm text-gray-600">
        <div class="flex justify-between">
          <span>Order number</span>
          <span class="font-semibold text-gray-900">#ME-{{ orderId }}</span>
        </div>
        <div class="mt-2 flex justify-between">
          <span>Amount paid</span>
          <span class="font-semibold text-gray-900">THB {{ total }}</span>
        </div>
      </div>

      <button
        class="mt-8 w-full rounded-full bg-gray-900 px-6 py-3 text-sm font-semibold text-white transition hover:bg-gray-800"
        @click="$emit('close')"
      >
        Back to shop
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    total: {
      type: Number,
      required: true
    },
    orderId: {
      type: String,
      required: true
    }
  }
};
</script>

