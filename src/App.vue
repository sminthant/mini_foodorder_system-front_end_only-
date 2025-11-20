<template>
  <div class="min-h-screen bg-gray-50 text-gray-900">
    <div class="mx-auto max-w-6xl px-6 py-12">
      <header class="flex flex-col gap-4 text-center lg:flex-row lg:items-center lg:justify-between lg:text-left">
        <div>
          <p class="text-sm font-semibold uppercase tracking-[0.2em] text-gray-500"> <span class=" text-red-500">Mini</span>FoodOrderSystem</p>
          <h1 class="mt-1 text-3xl font-bold text-gray-900">Eco-friendly essentials for everyday living</h1>
          <p class="mt-2 text-gray-600">
            Thoughtfully curated products that are sustainable, stylish, and made to last.
          </p>
        </div>
      </header>

      <div class="mt-10 grid gap-8 lg:grid-cols-[minmax(0,1fr)_320px]">
        <section class="space-y-6 lg:max-h-[calc(100vh-8rem)] lg:overflow-y-auto lg:pr-4">
          <div class="space-y-4 lg:sticky lg:top-0 lg:z-10 lg:bg-gray-50 lg:pb-4">
            <div class="flex items-center justify-between">
              <h2 class="text-xl font-semibold text-gray-900">Featured products</h2>
            </div>

            <div class="flex flex-wrap gap-3 text-sm font-medium text-gray-600">
              <button
                v-for="category in categories"
                :key="category"
                @click="selectedCategory = category"
                class="rounded-full border px-4 py-1 transition"
                :class="selectedCategory === category ? 'border-gray-900 bg-gray-900 text-white' : 'border-gray-200 bg-white hover:border-gray-300 hover:text-gray-900'"
              >
                {{ category }}
              </button>
            </div>
          </div>

          <div class="grid gap-6 sm:grid-cols-2">
            <!-- Product card component -->
            <ProductCards :products="filteredProducts" @add-to-cart="addtoCard" @remove-from-cart="removefromCart" />
          </div>
        </section>

        <AddtoCardLists
          :cart-items="cartItems"
          :subtotal="SubTotal"
          :tax="tax"
          :total="Checkout"
          @decrease="decreaseQty"
          @increase="increaseQty"
          @checkout="openCheckout"
        />
      </div>

      <CheckoutModal
        v-if="isCheckoutOpen && !isPaymentSuccess"
        :cart-items="cartItems"
        :subtotal="SubTotal"
        :tax="tax"
        :total="Checkout"
        @close="closeCheckout"
        @confirm="confirmPayment"
      />

      <PaymentSuccessModal
        v-if="isPaymentSuccess"
        :total="Checkout"
        :order-id="orderId"
        @close="resetCheckout"
      />
    </div>
  </div>
</template>


<script>
import ProductCards from './components/ProductCards.vue';
import AddtoCardLists from './components/AddtoCardLists.vue';
import CheckoutModal from './components/CheckoutModal.vue';
import PaymentSuccessModal from './components/PaymentSuccessModal.vue';
export default {
  components: {
    ProductCards,
    AddtoCardLists,
    CheckoutModal,
    PaymentSuccessModal
  },
  data() {
    return {
      products: [
        {
          id: 1,
          name: "Original Recipe Chicken",
          qty: 1,
          price: 129,
          category: "Chicken",
          image: "https://mojo.generalmills.com/api/public/content/QHZzPf1omUaoCsGXS_FguA_webp_base.webp?v=48abb6fc&t=191ddcab8d1c415fa10fa00a14351227",
          isAddtoCart: false
        },
        {
          id: 2,
          name: "Spicy Fried Chicken",
          qty: 1,
          price: 149,
          category: "Chicken",
          image: "https://www.kitchensanctuary.com/wp-content/uploads/2019/08/Korean-Fried-Chicken-square-FS-New-7377.jpg",
          isAddtoCart: false
        },
        {
          id: 3,
          name: "Zinger Burger",
          qty: 1,
          price: 169,
          category: "Burger",
          image: "https://burgerrecipes.sfo3.digitaloceanspaces.com/wp-content/uploads/2025/07/04004720/Homemade-KFC-Zinger-Burger2-500x500.png",
          isAddtoCart: false
        },
        {
          id: 4,
          name: "Cheese Chicken Burger",
          qty: 1,
          price: 159,
          category: "Burger",
          image: "https://www.borenos.com/wp-content/uploads/2025/01/Cheesy-Burger_Double_Ala-Carte_4.3.png",
          isAddtoCart: false
        },
        {
          id: 5,
          name: "French Fries",
          qty: 1,
          price: 79,
          category: "Sides",
          image: "https://www.inspiredtaste.net/wp-content/uploads/2022/10/Baked-French-Fries-Recipe-1200.jpg",
          isAddtoCart: false
        },
        {
          id: 6,
          name: "Mashed Potato",
          qty: 1,
          price: 69,
          category: "Sides",
          image: "https://www.seriouseats.com/thmb/tau6px4nP95rD-4UWJ8YnelHjXM=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/20241107-SEA-Thanksgiving-MHG-118-MashedPotatoes-MorganHuntGlaze-02-566bfd1adb0d4f228784f833cda03eda.jpg",
          isAddtoCart: false
        },
        {
          id: 7,
          name: "Pepsi",
          qty: 1,
          price: 45,
          category: "Drinks",
          image: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ90pBhti56F0VEPpu1A3ItikhKxbPFVUwxqA&s",
          isAddtoCart: false
        },
        {
          id: 8,
          name: "Iced Tea",
          qty: 1,
          price: 55,
          category: "Drinks",
          image: "https://bakingamoment.com/wp-content/uploads/2024/05/IMG_3367-iced-tea.jpg",
          isAddtoCart: false
        },
        {
          id: 9,
          name: "Ice Cream Cup",
          qty: 1,
          price: 59,
          category: "Desserts",
          image: "https://fruitbasket.limepack.com/5051-medium_default/printed-ice-cream-cups.jpg?aspect_ratio=1:1",
          isAddtoCart: false
        },
        {
          id: 10,
          name: "Chocolate Sundae",
          qty: 1,
          price: 69,
          category: "Desserts",
          image: "https://static01.nyt.com/images/2017/09/10/magazine/10ondessert/10ondessert-jumbo.jpg",
          isAddtoCart: false
        }
      ],
      cartItems: [],
      tax: 0.1,
      selectedCategory: 'All',
      isCheckoutOpen: false,
      isPaymentSuccess: false,
      orderId: '',
    }
  },
  computed: {
    categories() {
      const unique = Array.from(new Set(this.products.map(product => product.category)));
      return ['All', ...unique];
    },
    filteredProducts() {
      if (this.selectedCategory === 'All') {
        return this.products;
      }
      return this.products.filter(product => product.category === this.selectedCategory);
    },
    SubTotal() {
      return this.cartItems.reduce((total, item) => total + item.price * item.qty, 0);
    },
    Checkout() {
      return this.SubTotal + (this.SubTotal * this.tax);
    },
  },
  methods: {
    addtoCard(product) {
      product.isAddtoCart = true;
      this.cartItems.push(product);
    },
    removefromCart(product) {
      product.isAddtoCart = false;
      this.cartItems = this.cartItems.filter(item => item.id !== product.id);
    },
    decreaseQty(cartItem) {
      if (cartItem.qty > 1) {
        cartItem.qty--;
      }
    },
    increaseQty(cartItem) {
      if (cartItem.qty < 10) {
        cartItem.qty++;
      }
    },
    openCheckout() {
      if (this.cartItems.length > 0) {
        this.isCheckoutOpen = true;
        this.isPaymentSuccess = false;
        this.orderId = '';
      }
    },
    closeCheckout() {
      this.isCheckoutOpen = false;
    },
    confirmPayment() {
      this.isPaymentSuccess = true;
      this.orderId = Math.random().toString(36).substring(2, 7).toUpperCase();
    },
    resetCheckout() {
      this.isPaymentSuccess = false;
      this.isCheckoutOpen = false;
      this.cartItems.forEach(item => {
        item.isAddtoCart = false;
        item.qty = 1;
      });
      this.cartItems = [];
    }
  }
};
</script>