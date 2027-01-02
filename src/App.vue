<script setup>
import { ref, computed, watch, onMounted } from "vue";
import axios from "axios";
import { Modal } from "bootstrap";

//API網址
const apiUrl = import.meta.env.VITE_API_URL;
//申請路徑
const apiPath = import.meta.env.VITE_API_PATH;

//是否已登入
const isLoggedIn = ref(false);

// 產品列表
const products = ref([]);

//產品細節
const selectedProduct = ref(null);

//列表更新時 右邊細節也更著更新
watch(products, (newProducts) => {
  if (!selectedProduct.value) return;
  selectedProduct.value =
    newProducts.find((item) => item.id === selectedProduct.value.id) ?? null;
});

// 對應畫面上的 Modal 元素
const modalRef = ref(null);
//用來控制 Modal 的開關
let productModal = null;

const emptyProduct = {
  title: "",
  category: "",
  origin_price: "",
  price: "",
  unit: "",
  description: "",
  content: "",
  is_enabled: 0,
  imageUrl: "",
  imagesUrl: [],
};

const tempProduct = ref({
  ...emptyProduct,
  imagesUrl: [],
});

//依照有沒有id 決定視窗標題
const modalTitle = computed(() => {
  return tempProduct.value.id ? "編輯產品" : "新增產品";
});

// 登入表單資料
const user = ref({ username: "", password: "" });

// API
// 登入post
const login = () => {
  axios
    .post(`${apiUrl}/admin/signin`, user.value)
    .then((res) => {
      const { token, expired } = res.data;
      // 將token存進cookie
      document.cookie = `hexToken=${token}; expires=${new Date(expired).toUTCString()}`;
      // 之後的請求都帶上 token
      axios.defaults.headers.common["Authorization"] = token;
      isLoggedIn.value = true;
      getProducts();
    })
    .catch((err) => {
      console.log(err.response?.data);
      alert("登入失敗，請檢查帳號密碼");
    });
};

//取得產品列表 get
const getProducts = () => {
  axios
    .get(`${apiUrl}/api/${apiPath}/admin/products`)
    .then((res) => {
      products.value = res.data.products;
    })
    .catch((err) => {
      console.log(err.response?.data);
    });
};
//刪除產品DElETE
const deleteProduct = (id) => {
  if (confirm("確定要刪除嗎?")) {
    axios
      .delete(`${apiUrl}/api/${apiPath}/admin/product/${id}`)
      .then(() => {
        getProducts();
      })
      .catch((err) => {
        console.log(err.response?.data);
        alert("刪除失敗，請稍後再試");
      });
  }
};

//打開產品Modal
const openModal = () => {
  tempProduct.value = { ...emptyProduct, imagesUrl: [] };
  productModal.show();
};

//編輯產品modal
const openEditModal = (item) => {
  tempProduct.value = { ...item, imagesUrl: [...(item.imagesUrl ?? [])] };
  productModal.show();
};

//新增產品 Post
const postProduct = () => {
  axios
    .post(`${apiUrl}/api/${apiPath}/admin/product`, { data: tempProduct.value })
    .then(() => {
      productModal.hide();
      getProducts();
    })
    .catch((err) => {
      console.log(err.response?.data);
      alert("新增失敗，請確認欄位都有填寫");
    });
};

//編輯產品 put
const putProduct = () => {
  axios
    .put(`${apiUrl}/api/${apiPath}/admin/product/${tempProduct.value.id}`, {
      data: tempProduct.value,
    })
    .then(() => {
      productModal.hide();
      getProducts();
    })
    .catch((err) => {
      console.log(err.response?.data);
      alert("編輯失敗，請確認欄位都有填寫");
    });
};

//驗證登入post

const checkLogin = () => {
  const token = document.cookie
    .split("; ")
    .find((row) => row.startsWith("hexToken="))
    ?.split("=")[1];
  if (!token) return;
  axios.defaults.headers.common["Authorization"] = token;
  axios
    .post(`${apiUrl}/api/user/check`)
    .then(() => {
      isLoggedIn.value = true;
      getProducts();
    })
    .catch((err) => {
      isLoggedIn.value = false;
      console.log(err.response?.data);
    });
};
onMounted(() => {
  productModal = new Modal(modalRef.value);
  checkLogin();
});
</script>

<template>
  <!-- 已登入 -->
  <div v-if="isLoggedIn" class="container">
    <div class="row py-3">
      <div class="col-md-6">
        <h2>產品列表</h2>
        <button @click="openModal" type="button" class="btn btn-success">
          新增產品
        </button>
        <table class="table table-hover mt-4">
          <thead>
            <tr>
              <th width="150">產品名稱</th>
              <th width="120">原價</th>
              <th width="120">售價</th>
              <th width="150">是否啟用</th>
              <th width="120">查看細節</th>
              <th width="120">刪除</th>
              <th width="120">編輯</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in products" :key="item.id">
              <td width="150">{{ item.title }}</td>
              <td width="120">{{ item.origin_price }}</td>
              <td width="120">{{ item.price }}</td>
              <td width="150">
                <span v-if="item.is_enabled" class="text-success">啟用</span>
                <span v-else class="text-danger">未啟用</span>
              </td>
              <td width="120">
                <button
                  @click="selectedProduct = item"
                  type="button"
                  class="btn btn-primary"
                >
                  查看細節
                </button>
              </td>
              <td width="120">
                <button @click="deleteProduct(item.id)" class="btn btn-danger">
                  刪除
                </button>
              </td>
              <td width="120">
                <button
                  @click="openEditModal(item)"
                  type="button"
                  class="btn btn-warning"
                >
                  編輯
                </button>
              </td>
            </tr>
          </tbody>
        </table>
        <p>
          目前有 <span>{{ products.length }}</span> 項產品
        </p>
      </div>
      <div class="col-md-6">
        <h2>單一產品細節</h2>
        <template v-if="selectedProduct">
          <div class="card mb-3">
            <img
              :src="selectedProduct.imageUrl"
              class="card-img-top primary-image"
              alt="主圖"
            />
            <div class="card-body">
              <h5 class="card-title">
                {{ selectedProduct.title }}
                <span class="badge bg-primary ms-2">{{
                  selectedProduct.category
                }}</span>
              </h5>
              <p class="card-text">
                商品描述：{{ selectedProduct.description }}
              </p>
              <p class="card-text">商品內容：{{ selectedProduct.content }}</p>
              <div class="d-flex">
                <p class="card-text me-2">{{ selectedProduct.price }}</p>
                <p class="card-text text-secondary">
                  <del>{{ selectedProduct.origin_price }}</del>
                </p>
                元 / {{ selectedProduct.unit }}
              </div>
            </div>
          </div>
          <template
            v-for="(url, index) in selectedProduct.imagesUrl"
            :key="index"
          >
            <img :src="url" alt="產品圖片" class="images m-2" />
          </template>
        </template>
        <p v-else class="text-secondary">請選擇一個商品查看</p>
      </div>
    </div>
  </div>
  <!-- 未登入 -->
  <div v-else class="container">
    <div class="row justify-content-center">
      <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
      <div class="col-8">
        <form id="form" class="form-signin" @submit.prevent="login">
          <div class="form-floating mb-3">
            <input
              v-model="user.username"
              type="email"
              class="form-control"
              id="username"
              placeholder="name@example.com"
              required
              autofocus
            />
            <label for="username">Email address</label>
          </div>
          <div class="form-floating">
            <input
              v-model="user.password"
              type="password"
              class="form-control"
              id="password"
              placeholder="Password"
              required
            />
            <label for="password">Password</label>
          </div>
          <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
            登入
          </button>
        </form>
      </div>
    </div>
    <p class="mt-5 mb-3 text-muted">&copy; 2021~∞ - 六角學院</p>
  </div>
  <!-- 產品 Modal -->
  <div ref="modalRef" class="modal fade" tabindex="-1">
    <div class="modal-dialog modal-lg">
      <div class="modal-content">
        <!-- 上方：標題 -->
        <div class="modal-header">
          <h5 class="modal-title">{{ modalTitle }}</h5>
          <button
            type="button"
            class="btn-close"
            data-bs-dismiss="modal"
          ></button>
        </div>
        <!-- 中間：表單 -->
        <div class="modal-body">
          <div class="mb-3">
            <label for="title" class="form-label">產品名稱</label>
            <input
              v-model="tempProduct.title"
              id="title"
              type="text"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="category" class="form-label">分類</label>
            <input
              v-model="tempProduct.category"
              id="category"
              type="text"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="origin_price" class="form-label">原價</label>
            <input
              v-model="tempProduct.origin_price"
              id="origin_price"
              type="number"
              min="0"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="price" class="form-label">售價</label>
            <input
              v-model="tempProduct.price"
              id="price"
              type="number"
              class="form-control"
              min="0"
            />
          </div>
          <div class="mb-3">
            <label for="unit" class="form-label">單位</label>
            <input
              v-model="tempProduct.unit"
              id="unit"
              type="text"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="description" class="form-label">產品描述</label>
            <input
              v-model="tempProduct.description"
              id="description"
              type="text"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="content" class="form-label">產品內容</label>
            <input
              v-model="tempProduct.content"
              id="content"
              type="text"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="imageUrl" class="form-label">圖片網址</label>
            <input
              v-model="tempProduct.imageUrl"
              id="imageUrl"
              type="text"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <p class="form-label">副圖網址</p>
            <input
              v-for="(url, index) in tempProduct.imagesUrl"
              :key="index"
              v-model="tempProduct.imagesUrl[index]"
              type="text"
              class="form-control mb-2"
              placeholder="請輸入副圖網址"
            />
            <button
              @click="tempProduct.imagesUrl.push('')"
              type="button"
              class="btn btn-outline-primary btn-sm me-2"
            >
              新增副圖
            </button>
            <button
              @click="tempProduct.imagesUrl.pop()"
              type="button"
              class="btn btn-outline-danger btn-sm"
            >
              刪除最後一張
            </button>
          </div>
          <div class="form-check mb-3">
            <input
              v-model="tempProduct.is_enabled"
              :true-value="1"
              :false-value="0"
              id="is_enabled"
              type="checkbox"
              class="form-check-input"
            />
            <label for="is_enabled" class="form-check-label">是否啟用</label>
          </div>
        </div>

        <!-- 下方：按鈕 -->
        <div class="modal-footer">
          <button
            v-if="tempProduct.id"
            @click="putProduct"
            type="button"
            class="btn btn-primary"
          >
            儲存修改
          </button>
          <button
            v-else
            @click="postProduct"
            type="button"
            class="btn btn-primary"
          >
            確認新增
          </button>
          <button
            type="button"
            class="btn btn-secondary"
            data-bs-dismiss="modal"
          >
            取消
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
img {
  object-fit: contain;
  max-width: 100%;
}

.primary-image {
  height: 300px;
}

.images {
  height: 150px;
}
</style>
