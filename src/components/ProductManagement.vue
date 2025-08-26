<script setup lang="ts">
import { createColumnHelper } from '@tanstack/vue-table'
import { ref, reactive, computed, h } from 'vue'
import DataTable from './DataTable.vue'
import Button from './ui/Button.vue'
import Input from './ui/Input.vue'
import Label from './ui/Label.vue'
import ConfirmActionDialog from './ConfirmActionDialog.vue'

interface Product {
  id: number;
  name: string;
  category: string;
  price: number;
  stockQuantity: number;
  status: "in_stock" | "out_of_stock" | "discontinued";
  createdAt?: string;
}

// Data
const products = ref<Product[]>([
  { id: 1, name: 'Product 1', category: 'item1', price: 999, stockQuantity: 56, status: 'in_stock', createdAt: new Date('2025-01-01').toISOString() },
  { id: 2, name: 'Product 2', category: 'item2', price: 248, stockQuantity: 45, status: 'in_stock', createdAt:  new Date('2025-01-02').toISOString()},
  { id: 3, name: 'Product 3', category: 'item2', price: 42, stockQuantity: 1, status: 'out_of_stock', createdAt: new Date('2025-01-03').toISOString() },
  { id: 4, name: 'Product 4', category: 'item1', price: 567, stockQuantity: 23, status: 'discontinued', createdAt: new Date('2025-01-04').toISOString() },
])

const loading = ref(false)
const showProductForm = ref(false)
const showDeleteDialog = ref(false)
const editingProduct = ref<Product | null>(null)
const productToDelete = ref<Product | null>(null)

const productForm = reactive({
  name: '',
  category: '',
  price: 0,
  stockQuantity: 0,
  status: 'product' as Product['status'],
  createdAt: '',
})

// Table setup
const columnHelper = createColumnHelper<Product>()

const columns = [
  columnHelper.accessor('name', {
    header: 'Name',
    cell: ({ getValue }) => getValue(),
  }),
  columnHelper.accessor('category', {
    header: 'category',
    cell: ({ getValue }) => getValue(),
  }),
  columnHelper.accessor('price', {
    header: 'Price',
    cell: ({ getValue }) => `$${getValue().toFixed(2)}`,
  }),
  columnHelper.accessor('stockQuantity', {
    header: 'Stock Quantity',
    cell: ({ getValue }) => {
      const stockQuantity = getValue()
      return h('span', {
        class: stockQuantity < 10 ? 'text-red-600' : ''
      }, stockQuantity)
    },
  }),
  columnHelper.accessor('status', {
    header: 'Status',
    cell: ({ getValue }) => {
      const status = getValue()
      const statusColors = {
        in_stock: 'bg-green-100 text-green-800',
        out_of_stock: 'bg-gray-100 text-gray-800',
        discontinued: 'bg-orange-100 text-orange-800',
      }
      return h('span', {
        class: `inline-flex px-2 py-1 text-xs font-semibold rounded-full ${statusColors[status]}`
      }, status.charAt(0).toUpperCase() + status.slice(1))
    },
  }),
  columnHelper.accessor('createdAt', {
    header: 'Created at',
    cell: ({ getValue }) => getValue() || 'Never',
  }),
  columnHelper.display({
    id: 'actions',
    header: 'Actions',
    cell: ({ row: { original } }) => {
      return h('div', { class: 'flex gap-2' }, [
        h(Button, {
          variant: 'outline',
          size: 'sm',
          onClick: () => editProduct(original)
        }, () => 'Edit'),
        h(Button, {
          variant: 'destructive',
          size: 'sm',
          onClick: () => confirmDelete(original)
        }, () => 'Delete'),
      ])
    },
  }),
]
const isEditing = computed(() => editingProduct.value !== null)

const resetForm = () => {
  productForm.name = ''
  productForm.category = ''
  productForm.price = 0
  productForm.stockQuantity = 0
  productForm.status = 'in_stock'
  productForm.createdAt = ''

}

const openProductForm = () => {
  resetForm()
  editingProduct.value = null
  showProductForm.value = true
}

const editProduct = (product: Product) => {
  editingProduct.value = product
  productForm.category = product.category
  productForm.price = product.price
  productForm.stockQuantity = product.stockQuantity
  productForm.status = product.status
  showProductForm.value = true
}

const saveProduct = () => {
  if (!productForm.name || !productForm.stockQuantity) return

  loading.value = true

  
  setTimeout(() => {
    if (isEditing.value && editingProduct.value) {
      const index = products.value.findIndex(u => u.id === editingProduct.value!.id)
      if (index !== -1) {
        products.value[index] = {
          ...editingProduct.value,
          name: productForm.name,
          category: productForm.category,
          price: productForm.price,
          stockQuantity: productForm.stockQuantity,
          status: productForm.status,
        }
      }
    } else {
      // Add new product
      const newProduct: Product = {
        id: Math.max(...products.value.map(u => u.id)) + 1,
        name: productForm.name,
        category: productForm.category,
        price: productForm.price,
        stockQuantity: productForm.stockQuantity,
        status: productForm.status,
        createdAt: new Date().toISOString(),
      }
      products.value.push(newProduct)
    }

    loading.value = false
    showProductForm.value = false
    editingProduct.value = null
    products.value = [...products.value]
  }, 1000)
}

const confirmDelete = (product: Product) => {
  productToDelete.value = product
  showDeleteDialog.value = true
}

const deleteProduct = () => {
  if (productToDelete.value) {
    products.value = products.value.filter(u => u.id !== productToDelete.value!.id)
    productToDelete.value = null
    showDeleteDialog.value = false
  }
}

const cancelDelete = () => {
  productToDelete.value = null
  showDeleteDialog.value = false
}

const cancelForm = () => {
  showProductForm.value = false
  editingProduct.value = null
  resetForm()
}
</script>

<template>
  <div class="space-y-6">
    <div class="flex items-center justify-between">
      <div>
        <h1 class="text-3xl font-bold text-gray-900">Product Management</h1>
        <p class="text-gray-500">Manage products</p>
      </div>
      <Button @click="openProductForm" class="bg-blue-600 hover:bg-blue-700">
        Add New Product
      </Button>
    </div>

    <div class="bg-white rounded-lg shadow">
      <DataTable :data="products" :columns="columns" :loading="false" />
    </div>
    
    <div v-if="showProductForm" class="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-50">
      <div class="bg-white rounded-lg p-6 w-full max-w-md mx-4">
        <h2 class="text-xl font-semibold mb-4">
          {{ isEditing ? 'Edit User' : 'Add New User' }}
        </h2>

        <form @submit.prevent="saveProduct" class="space-y-4">
          <div>
            <Label for="name">Name</Label>
            <Input id="name" v-model="productForm.name" type="text" placeholder="Enter product name" required class="mt-1" />
          </div>

          <div>
            <Label for="email">Category</Label>
            <Input id="email" v-model="productForm.category" type="text" placeholder="Enter category" required
              class="mt-1" />
          </div>

          <div>
            <Label for="role">Price</Label>
            <div class="relative w-full">
              <span class="absolute left-3 top-1/2 -translate-y-1/2 text-muted-foreground text-sm">
                $
              </span>
              <Input id="role" :model-value="String(productForm.price)" @update:model-value="productForm.price = Number($event)" type="number" placeholder="Enter user role" required
                class="mt-1 pl-6" min="0" step="0.01"/>
            </div>
          </div>
          <div>
            <Label for="role">Stock quantity</Label>
            <Input id="stockQuantity" :model-value="String(productForm.stockQuantity)" @update:model-value="productForm.stockQuantity = Number($event)" type="number" placeholder="Enter category" required
              class="mt-1" />
          </div>

          <div>
            <Label for="status">Status</Label>
            <select id="status" v-model="productForm.status"
              class="mt-1 flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
              <option value="in_stock">In stock</option>
              <option value="out_of_stock">Out of stock</option>
              <option value="discontinued">Discontinued</option>
            </select>
          </div>

          <div class="flex gap-3 pt-4">
            <Button type="submit" :disabled="loading" class="flex-1 bg-blue-600 hover:bg-blue-700">
              {{ loading ? 'Saving...' : (isEditing ? 'Update Project' : 'Create Product') }}
            </Button>
            <Button type="button" variant="outline" @click="cancelForm" class="flex-1">
              Cancel
            </Button>
          </div>
        </form>
      </div>
    </div>

    <ConfirmActionDialog v-model:open="showDeleteDialog" title="Delete Product"
      :description="`Are you sure you want to delete ${productToDelete?.name}? This action cannot be undone.`"
      action-variant="destructive" @continue-action="deleteProduct" @cancel-action="cancelDelete" />
  </div>
</template>