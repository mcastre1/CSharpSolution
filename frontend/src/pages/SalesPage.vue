<script setup>
import { onMounted, ref } from "vue";
import { getAllSalesReps } from "../services/salesRepService";
import { getAllCustomers } from "../services/customerService";
import { getAllProducts } from "../services/productService";
import { MDBBtn } from "mdb-vue-ui-kit";

const selectedSalesRep = ref();
const selectedCustomer = ref();
const selectedProduct = ref();
const salesreps = ref([]);
const customers = ref([]);
const products = ref([]);
const saleItems = ref([]);

onMounted(async () => {
    salesreps.value = await getAllSalesReps();
    customers.value = await getAllCustomers();
    products.value = await getAllProducts();
});

function addSelectedProduct(){
    saleItems.value.push(selectedProduct.value);
    selectedProduct.value = null;
}

</script>

<template>
  <div class="sales-order-container">

    <div class="page-card">
      <h2>Create Sales Order</h2>

      <div class="form-grid">

        <!-- Sales Rep -->
        <div class="form-group">
          <label>Sales Representative</label>
          <select v-model="selectedSalesRep" class="modern-select">
            <option disabled value="">Select a sales rep</option>
            <option
              v-for="rep in salesreps"
              :key="rep.id"
              :value="rep"
            >
              {{ rep.firstName }} {{ rep.lastName }}
            </option>
          </select>

          <div v-if="selectedSalesRep" class="selected-pill">
            {{ selectedSalesRep.firstName }}
            {{ selectedSalesRep.lastName }}
          </div>
        </div>

        <!-- Customer -->
        <div class="form-group">
          <label>Customer</label>
          <select v-model="selectedCustomer" class="modern-select">
            <option disabled value="">Select a customer</option>
            <option
              v-for="customer in customers"
              :key="customer.id"
              :value="customer"
            >
              {{ customer.firstName }}
            </option>
          </select>

          <div v-if="selectedCustomer" class="selected-pill">
            {{ selectedCustomer.firstName }}
          </div>
        </div>

      </div>

      <!-- Product Selector -->
      <div class="form-group mt">
        <label>Add Product</label>

        <select v-model="selectedProduct" class="modern-select">
          <option disabled value="">Select a product</option>

          <option
            v-for="product in products"
            :key="product.id"
            :value="product"
          >
            {{ product.name }} (${{ product.price }})
          </option>
        </select>
      </div>

      <!-- Product Preview -->
      <div
        v-if="selectedProduct"
        class="product-preview"
      >
        <div>
          <h4>{{ selectedProduct.name }}</h4>
          <span class="price">
            ${{ selectedProduct.price }}
          </span>
        </div>

        <MDBBtn
          color="primary"
          @click="addSelectedProduct"
        >
          Add To Sale
        </MDBBtn>
      </div>

      <!-- Sale Items -->
      <div
        v-if="saleItems.length"
        class="sale-items-section"
      >
        <h3>Sale Items</h3>

        <table class="sales-table">
          <thead>
            <tr>
              <th>Product</th>
              <th>Price</th>
            </tr>
          </thead>

          <tbody>
            <tr
              v-for="item in saleItems"
              :key="item.id"
            >
              <td>{{ item.name }}</td>
              <td>${{ item.price }}</td>
            </tr>
          </tbody>
        </table>

        <div class="total-row">
          <span>Total</span>
          <span>
            ${{ saleItems.reduce((sum, item) => sum + item.price, 0) }}
          </span>
        </div>

        <MDBBtn
          color="success"
          size="lg"
          class="submit-btn"
        >
          Send Order
        </MDBBtn>
      </div>

    </div>
  </div>
</template>

<style>
.sales-order-container {
  max-width: 1100px;
  margin: 40px auto;
  padding: 20px;
}

.page-card {
  background: white;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,.08);
}

.page-card h2 {
    color: #3b3b3b;
  margin-bottom: 25px;
  font-weight: 700;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 8px;
  font-weight: 600;
}

.modern-select {
  padding: 12px;
  border-radius: 10px;
  border: 1px solid #dcdcdc;
  font-size: 15px;
}

.modern-select:focus {
  outline: none;
  border-color: #3b71ca;
  box-shadow: 0 0 0 4px rgba(59, 113, 202, .15);
}

.selected-pill {
  margin-top: 10px;
  display: inline-block;
  background: #eef4ff;
  color: #3b71ca;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: .9rem;
}

.mt {
  margin-top: 25px;
}

.product-preview {
  margin-top: 20px;
  background: #f8f9fa;
  padding: 20px;
  border-radius: 12px;

  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  color: #198754;
  font-weight: bold;
}

.sale-items-section {
  margin-top: 30px;
}

.sales-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

.sales-table th {
  background: #f5f6f7;
  text-align: left;
  padding: 12px;
}

.sales-table td {
  padding: 12px;
  border-bottom: 1px solid #eee;
}

.sales-table tr:hover {
  background: #fafafa;
}

.total-row {
  margin-top: 15px;
  display: flex;
  justify-content: flex-end;
  gap: 15px;
  font-size: 1.2rem;
  font-weight: 700;
}

.submit-btn {
  margin-top: 20px;
  width: 100%;
}

@media (max-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr;
  }

  .product-preview {
    flex-direction: column;
    gap: 15px;
    align-items: stretch;
  }
}
</style>