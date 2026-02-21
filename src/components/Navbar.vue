<template>
  <nav class="nav">
    <a href="" class="nav__logo">
      <img src="@/assets/img/nav-logo.svg" alt="">
      <span>VUE WEATHER</span>
    </a>
    <div class="nav__right">
      <button class="nav__right-theme">
        <img src="@/assets/img/blob.svg" alt="">
      </button>
      <input 
      type="text" 
      class="nav__right-inp"
      placeholder="Выбрать город"
      v-model="query"
      @keydown.enter="getWeather(query)"
      >
    </div>
  </nav>
</template>

<script>
import { mapActions } from "vuex";
export default {
  data(){
    return {
      query: ""
    }
  },
  methods: {
    ...mapActions(['getWeather']),
  }
}
</script>

<style lang="scss">
@import "@/assets/style/main.scss";
@import "@/assets/style/fonts.scss";

.nav{
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 0 30px;
  @include media(600) {
    display: flex;
    flex-direction: column;
    gap: 25px;
  }
  &__logo{
    display: flex;
    align-items: center;
    gap: 20px;
    @include media(900) {
      gap: 18px;
    }
    @include media(800) {
      gap: 16px;
    }
    @include media(700) {
      gap: 14px;
    }
    & img {
      @include media(900) {
        width: 60px;
        height: 60px;
      }
      @include media(800) {
        width: 55px;
        height: 55px;
      }
      @include media(700) {
        width: 50px;
        height: 50px;
      }
    }
    & span{
      color: rgba(71, 147, 255, 1);
      font-size: 25px;
      line-height: 30px;
      font-weight: 700;
      text-transform: uppercase;
      @include media(900) {
        font-size: 24px;
        line-height: 29px;
      }
      @include media(800) {
        font-size: 23px;
        line-height: 28px;
      }
      @include media(700) {
        font-size: 22px;
        line-height: 27px;
      }
      @include media(600) {
        font-size: 21px;
        line-height: 26px;
      }
      @include media(500) {
        font-size: 20px;
        line-height: 25px;
      }
      @include media(400) {
        font-size: 19px;
        line-height: 24px;
      }
    }
  }
  &__right{
    display: flex;
    align-items: center;
    gap: 20px;
    @include media(900) {
      gap: 18px;
    }
    @include media(800) {
      gap: 16px;
    }
    @include media(700) {
      gap: 14px;
    }
    &-inp{
      border-radius: 10px;
      background: rgba(71, 147, 255, 0.2);
      padding: 9px 20px;
      &::placeholder{
        color: rgba(0, 0, 0, 1);
        font-size: 16px;
        line-height: 20px;
        font-weight: 500;
        @include media(800) {
          font-size: 15px;
          line-height: 18px;
        }
      }
    }
  }
}
</style>