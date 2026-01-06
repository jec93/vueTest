<script setup>
  import { computed, ref } from 'vue'
  // import Parent from './components/Parent.vue'
  // const message = ref('Hello Vue!')
  // const count = ref(0)

// import { RouterLink, RouterView } from 'vue-router'
// import HelloWorld from './components/HelloWorld.vue'

  // const imageUrl = ref('/path/to/image.png')
  // const imageAlt = ref('이미지 설명')
  // const isDisabled = ref(false)
  // const attributeName = ref('title')
  // const value = ref('툴팁 텍스트')
  // const objectOfAttrs = ref({
  // id: 'container',
  // class: 'wrapper'
  // })

  // const score = ref(65)

  // const isVisible = ref(true)

  // const items = ref([
  // { id: 1, name: '사과' },
  // { id: 2, name: '바나나' },
  // { id: 3, name: '오렌지' }
  // ])
  // const user = ref({
  // name: '홍길동', // key="name", value="홍길동", index=0
  // age: 30, //key="age", value=30, index=1
  // city: '서울' //key="city", value="서울", index=2
  // })

  // const count = ref(0)
  // const query = ref('')
  // const eventName = ref('click')
  // const handleClick = () => {
  // console.log('클릭됨')
  // }
  // const onSubmit = () => {
  // console.log('폼 제출')
  // }
  // const search = () => {
  // console.log('검색:', query.value)
  // }
  // const handleEvent = () => {
  // console.log('동적 이벤트 발생')
  // }

  // const text = ref('')
  // const checked = ref(false)
  // const fruits = ref([])
  // const gender = ref('')
  // const selected = ref('')
  // const lazyText = ref('')
  // const numberValue = ref(0)
  // const trimmedText = ref('')

  const products = ref([
    { id: 1, name: '노트북', price: 1500000, quantity: 1 },
    { id: 2, name: '마우스', price: 30000, quantity: 0 },
    { id: 3, name: '키보드', price: 80000, quantity: 0 }
  ])
  // Computed 1: 총 상품 수
  const totalItems = computed(() => {
    return products.value.reduce((sum, product) => {
    return sum + product.quantity
    }, 0)
  })

  // Computed 2: 상품 금액 합계
  const subtotal = computed(() => {
    return products.value.reduce((sum, product) => {
    return sum + (product.price * product.quantity)
    }, 0)
  })
  // Computed 3: 무료 배송 여부 (5만원 이상)
  const isFreeShipping = computed(() => {
    return subtotal.value >= 50000
  })
  // Computed 4: 배송비
  const shippingCost = computed(() => {
    return isFreeShipping.value ? 0 : 3000
  })
  // Computed 5: 무료 배송까지 남은 금액
  const freeShippingRemaining = computed(() => {
    return Math.max(0, 50000 - subtotal.value)
  })

  // Computed 6: 할인 금액 (10만원 이상 구매 시 5% 할인)
  const discount = computed(() => {
    return subtotal.value >= 100000 ? Math.floor(subtotal.value * 0.05) : 0
  })
  // Computed 7: 최종 금액
  const finalTotal = computed(() => {
    return subtotal.value + shippingCost.value - discount.value
  })
  // 수량 증가
  const increaseQuantity = (id) => {
    const product = products.value.find(p => p.id === id)
    if (product) {
    product.quantity++
    }
  }
  // 수량 감소
  const decreaseQuantity = (id) => {
    const product = products.value.find(p => p.id === id)
    if (product && product.quantity > 0) {
    product.quantity--
    }
  }
  </script>

<template>
  <!-- <header>
    <img alt="Vue logo" class="logo" src="@/assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld msg="You did it!" />

      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav>
    </div>
  </header> -->
  <!-- <div>
    <h1>{{ message }}</h1>
    <button @click="count++">클릭: {{ count }}</button>

    <img :src="imageUrl" :alt="imageAlt">
    <button :disabled="isDisabled">버튼</button>
    <div :[attributeName]="value">동적 속성</div>
    <div v-bind="objectOfAttrs">여러 속성</div>

    {{ score }}
    <p v-if="score >= 90">우수</p>
    <p v-else-if="score >= 70">양호</p>
    <p v-else-if="score >= 50">보통</p>
    <p v-else>미흡</p>
    <button @click="score += 10">점수 올리기</button>

    <p v-show="isVisible">v-show는 CSS display로 제어</p>
    <button @click="isVisible = !isVisible">토글</button>

    <ul>
    <li v-for="(item, index) in items" :key="item.id">
    {{ index }}: {{ item.name }}
    </li>
    </ul>
    <ul>
    <li v-for="(value, key, index) in user" :key="key">
    {{ key }}: {{ value }}
    </li>
    </ul>
    <span v-for="n in 5" :key="n">{{ n }} </span>

    <button @click="handleClick">클릭</button>
    <button @click="count++">카운트: {{ count }}</button>
    <form @submit.prevent="onSubmit">
    <input @keyup.enter="search" v-model="query">
    </form>
    <button @[eventName]="handleEvent">동적
    이벤트</button>

    <input v-model="text" placeholder="텍스트 입력">
    <p>입력값: {{ text }}</p>
    <input type="checkbox" v-model="checked" id="checkbox">
    <label for="checkbox">{{ checked }}</label>
    <div>
    <input type="checkbox" value="사과" v-model="fruits" id="apple">
    <label for="apple">사과</label>
    <input type="checkbox" value="바나나" v-model="fruits" id="banana">
    <label for="banana">바나나</label>
    <p>선택: {{ fruits }}</p>
    </div>
    <input type="radio" value="남성" v-model="gender" id="male">
    <label for="male">남성</label>
    <input type="radio" value="여성" v-model="gender" id="female">
    <label for="female">여성</label>
    <p>성별: {{ gender }}</p>
    <select v-model="selected">
    <option disabled value="">선택하세요</option>
    <option>서울</option>
    <option>부산</option>
    <option>대구</option>
    </select>
    <p>선택된 도시: {{ selected }}</p>
    <input v-model.lazy="lazyText">
    <input v-model.number="numberValue" type="number">
    <input v-model.trim="trimmedText">
    <br>
    <Parent />
  </div> -->
  <!-- <RouterView /> -->
   <div class="shopping-cart">
    <h2> 쇼핑 카트</h2>
    <!-- 상품 목록 -->
    <div class="products">
      <h3>상품 목록</h3>
      <div v-for="product in products" :key="product.id" class="product-item">
        <div class="product-info">
          <strong>{{ product.name }}</strong>
          <span class="price">{{ product.price.toLocaleString() }}원</span>
        </div>
        <div class="quantity-control">
          <button @click="decreaseQuantity(product.id)">-</button>
          <span class="quantity">{{ product.quantity }}</span>
          <button @click="increaseQuantity(product.id)">+</button>
        </div>
      </div>
    </div>
    쇼핑 카트 예제(#1)
    <!-- 계산 결과 (Computed) -->
    <div class="summary">
      <h3>주문 요약</h3>
        <div class="summary-item">
          <span>총 상품 수:</span>
          <strong>{{ totalItems }}개</strong>
        </div>
        <div class="summary-item">
          <span>상품 금액:</span>
          <strong>{{ subtotal.toLocaleString() }}원</strong>
        </div>
        <div class="summary-item">
          <span>배송비:</span>
          <strong :class="{ free: isFreeShipping }">
          {{ shippingCost.toLocaleString() }}원
          <span v-if="isFreeShipping" class="badge">무료</span>
          </strong>
        </div>
        <div class="summary-item">
          <span>할인:</span>
          <strong class="discount">-{{ discount.toLocaleString() }}원</strong>
        </div>
        <div class="summary-item total">
          <span>최종 금액:</span>
          <strong class="total-price">{{ finalTotal.toLocaleString() }}원</strong>
      </div> 
      <p v-if="!isFreeShipping" class="free-shipping-message">
      {{ freeShippingRemaining.toLocaleString() }}원 더 구매하시면 무료 배송!
      </p>
      <button class="checkout-btn">결제하기</button>
    </div>
  </div>
</template>

<style scoped>
/* header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
} */

 .shopping-cart {
  max-width: 800px;
  margin: 20px auto;
  padding: 20px;
}
h2 {
  color: #2c3e50;
  text-align: center;
  margin-bottom: 30px;
}
h3 {
  color: #2c3e50;
  margin-top: 0;
  margin-bottom: 20px;
}
.products {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  margin-bottom: 20px;
}
.product-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  border-bottom: 1px solid #eee;
}
.product-item:last-child {
  border-bottom: none;
}
.product-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.product-info strong {
  font-size: 16px;
  color: #2c3e50;
}

.price {
  color: #7f8c8d;
  font-size: 14px;
}
.quantity-control {
  display: flex;
  align-items: center;
  gap: 15px;
}
.quantity-control button {
  width: 32px;
  height: 32px;
  border: 2px solid #3498db;
  background: white;
  color: #3498db;
  border-radius: 4px;
  cursor: pointer;
  font-size: 18px;
  font-weight: bold;
}
.quantity-control button:hover {
  background: #3498db;
  color: white;
}
.quantity {
  min-width: 30px;
  text-align: center;
  font-weight: 600;
  font-size: 16px;
}
.summary {
  background: white;
  padding: 25px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
.summary-item {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-bottom: 1px solid #eee;
}
.summary-item.total {
  border-top: 2px solid #2c3e50;
  border-bottom: none;
  margin-top: 10px;
  padding-top: 15px;
}
.summary-item span {
  color: #7f8c8d;
}
.summary-item strong {
  color: #2c3e50;
  font-size: 16px;
}
.discount {
  color: #e74c3c !important;
}
.total-price {
  font-size: 24px !important;
  color: #3498db !important;
}
.free {
  color: #27ae60 !important;
}
.badge {
  background: #27ae60;
  color: white;
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 12px;
  margin-left: 5px;
}
.free-shipping-message {
  margin-top: 15px;
  padding: 12px;
  background: #e8f4f8;
  border-left: 4px solid #3498db;
  border-radius: 4px;
  color: #2c3e50;
  font-size: 14px;
}
.checkout-btn {
  width: 100%;
  padding: 15px;
  margin-top: 20px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 18px;
  font-weight: 600;
  cursor: pointer;
}
.checkout-btn:hover {
  background: #2980b9;
}

</style>
