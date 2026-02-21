<template>
  <div class="main__week-day" @click="OpenModal">
    <h3 class="main__week-day-title">{{ getWeekDay.charAt().toUpperCase() + getWeekDay.slice(1) }}</h3>
    <p class="main__week-day-date">{{ getDay + ' ' + getMonth }}</p>
    <div class="main__week-day-img">
        <img src="@/assets/img/sun.svg" alt="" v-if="description == 'ясно'">
            <img src="@/assets/img/haze.png" alt="" v-else-if="description == 'мгла'">
            <img src="@/assets/img/fog.png" alt="" v-else-if="description == 'туман'">
            <img src="@/assets/img/fog.png" alt="" v-else-if="description == 'дым'">
            <img src="@/assets/img/pasmurno.svg" alt="" v-else-if="description == 'пасмурно'">
            <img src="@/assets/img/clouds.png" alt="" v-else-if="description == 'облачно'">
            <img src="@/assets/img/partly-cloudy-sun.png" alt="" v-else-if="description == 'небольшая облачность'">
            <img src="@/assets/img/partly-cloudy-sun.png" alt="" v-else-if="description == 'переменная облачность'">
            <img src="@/assets/img/partly-cloudy.png" alt="" v-else-if="description == 'облачно с прояснениями'">
            <img src="@/assets/img/storm.png" alt="" v-else-if="description == 'гроза'">
            <img src="@/assets/img/rainy-storm.png" alt="" v-else-if="description == 'гроза с дождем'">
            <img src="@/assets/img/rain.png" alt="" v-else-if="description == 'дождь'">
            <img src="@/assets/img/rain.png" alt="" v-else-if="description == 'небольшой дождь'">
            <img src="@/assets/img/rain.png" alt="" v-else-if="description == 'небольшая морось'">
            <img src="@/assets/img/small-snow.png" alt="" v-else-if="description == 'небольшой снег'">
            <img src="@/assets/img/rainsnow.png" alt="" v-else-if="description == 'снег с дождём'">
            <img src="@/assets/img/small-snow.png" alt="" v-else-if="description == 'небольшой снегопад'">
            <img src="@/assets/img/snow.png" alt="" v-else-if="description == 'снег'">
            <img src="@/assets/img/clouds.png" alt="" v-else>
    </div>
    <p class="main__week-day-temp">
        <span>{{ Math.round(dayObj.temp.max) }}°</span>
        <span>{{ Math.round(dayObj.temp.min) }}°</span>
    </p>
    <p class="main__week-day-descr">{{ dayObj.weather[0].description }}</p>
  </div>
</template>

<script>
import unix from "@/timestamp";
export default {
  props: {
    dayObj: Object,
    index: Number
  },
  emits: ['select'],
  computed: {
    description(){
      return this.dayObj.weather[0].description
    },
    getWeekDay(){
      return unix(this.dayObj.dt, 'weekday')
    },
    getDay(){
      return unix(this.dayObj.dt, 'day')
    },
    getMonth(){
      return unix(this.dayObj.dt, 'month')
    }
  },
  methods: {
    OpenModal() {
      this.$emit('select', this.index)
      this.$store.commit('Openmodal')
    }
  }
}
</script>

<style lang="scss">
.main__week-day{
  border-radius: 10px;
  background: rgba(71, 147, 255, 0.2);
  padding: 11px;
  &-title{
    width: 131px;
    color: rgba(0, 0, 0, 1);
    font-size: 18px;
    font-weight: 500;
    line-height: 22px;
  }
  &-date{
    color: rgba(147, 156, 176, 1);
    font-size: 14px;
    line-height: 17px;
    margin: 7px 0 11px;
  }
  &-img{
    width: 48px;
    height: 48px;
    & img{
      width: 100%;
      height: 100%;
    }
  }
  &-temp{
    display: flex;
    flex-direction: column;
    margin: 13px 0 6px;
    & span:nth-of-type(1){
      color: rgba(0, 0, 0, 1);
      font-size: 18px;
      font-weight: 500;
      line-height: 22px;
    }
    & span:nth-of-type(2){
      color: rgba(147, 156, 176, 1);
      font-size: 13px;
      line-height: 16px;
    }
  }
  &-descr{
    color: rgba(147, 156, 176, 1);
    font-size: 13px;
    line-height: 16px;
  }
}
</style>