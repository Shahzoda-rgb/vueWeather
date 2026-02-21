<template>
  <div class="main__content">
    <div class="main__content-left">
        <p class="main__content-degree">{{ Math.round(getFullWeather.current.temp) }}°</p>
        <p class="main__content-today">Сегодня</p>
        <p class="main__content-time">Время: {{ time }}</p>
        <p class="main__content-city">Город: {{ getFullWeather.name }}</p>
        <div class="main__content-img">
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
            <img src="@/assets/img/small-snow.png" alt="" v-else-if="description == 'небольшой снегопад'">
            <img src="@/assets/img/snow.png" alt="" v-else-if="description == 'снег'">
            <img src="@/assets/img/clouds.png" alt="" v-else>
        </div>
    </div>
    <div class="main__content-right">
        <img src="@/assets/img/cloud-bg.png" alt="" class="main__content-cloud">
        <div class="main__content-items">
            <div class="main__content-item">
                <div class="main__content-icon">
                    <img src="@/assets/img/temp.svg" alt="">
                </div>
                <span>Температура</span>
            </div>
            <div class="main__content-item">
                <div class="main__content-icon">
                    <img src="@/assets/img/pressure.svg" alt="">
                </div>
                <span>Давление</span>
            </div>
            <div class="main__content-item">
                <div class="main__content-icon">
                    <img src="@/assets/img/osadki.svg" alt="">
                </div>
                <span>Осадки</span>
            </div>
            <div class="main__content-item">
                <div class="main__content-icon">
                    <img src="@/assets/img/wind.svg" alt="">
                </div>
                <span>Ветер</span>
            </div>
        </div>
        <div class="main__content-info">
            <p>{{ Math.round(getFullWeather.current.temp) }}° - ощущается как {{ Math.round(getFullWeather.current.feels_like) }}°</p>
            <p>{{ getFullWeather.current.pressure }} мм ртутного столба - {{ (() => {
                  const p = this.getFullWeather.current.pressure 
                  if (p > 1014) return 'Высокое'
                  if (p >= 1000) return 'Нормальное'
                  return 'Низкое'})() }}
            </p>
            <p>{{ getFullWeather.current.weather[0].main }}</p>
            <p>
                {{ Math.round(getFullWeather.current.wind_speed) }} м/с 
                {{
                    (() => {
                    const dirs = ["Север","Северо-восток","Восток","Юго-восток","Юг","Юго-запад","Запад","Северо-запад"];
                    return dirs[Math.round((getFullWeather.current.wind_deg + 22.5)/45) % 8];
                    })()
                }} - 
                {{
                    getFullWeather.current.wind_speed < 3 ? "легкий" : getFullWeather.current.wind_speed < 7 ? "средний" : "сильный"
                }} ветер
            </p>       
        </div>
    </div>
  </div>
  
</template>

<script>
import moment from "moment-timezone";
import { mapGetters } from "vuex";
export default {
    computed: {
        ...mapGetters(['getFullWeather']),
        description(){
            return this.getFullWeather.current.weather[0].description
        },
        time(){
			return moment().tz(this.getFullWeather.timezone).format('HH:mm')
		}
    }
}
</script>

<style lang="scss">
@import "@/assets/style/main.scss";
@import "@/assets/style/fonts.scss";

.main__content{
    display: flex;
    justify-content: space-between;
    gap: 32px;
    @include media(800) {
        display: flex;
        align-items: center;
        flex-direction: column;
        gap: 30px;
    }
    &-left{
        position: relative;
        padding: 20px;
        border-radius: 20px;
        box-shadow: 2px 5px 25px -3px rgba(180, 180, 180, 0.25);
        background: rgba(255, 255, 255, 1);
        max-width: 400px;
        width: 100%;
        @include media(900) {
            width: 80%;
            padding: 16px;
        }
        @include media(800) {
            width: 100%;
            padding: 20px;
        }
    }
    &-degree{
        color: rgba(71, 147, 255, 1);
        font-size: 96px;
        line-height: 117px;
        font-weight: 500;
        @include media(900) {
            font-size: 90px;
            line-height: 110px;
        }
        @include media(800) {
            font-size: 85px;
            line-height: 100px;
        }
        @include media(700) {
            font-size: 80px;
            line-height: 90px;
        }
        @include media(600) {
            font-size: 75px;
            line-height: 85px;
        }
    }
    &-today{
        color: rgba(0, 0, 0, 1);
        font-size: 40px;
        line-height: 1;
        @include media(900) {
            font-size: 38px;
        }
        @include media(800) {
            font-size: 36px;
        }
        @include media(700) {
            font-size: 34px;
        }
        @include media(600) {
            font-size: 32px;
        }
    }
    &-time{
        color: rgba(147, 156, 176, 1);
        font-size: 25px;
        line-height: 1;
        margin: 31px 0 14px;
        @include media(900) {
            font-size: 24px;
            margin: 29px 0 12px;
        }
        @include media(800) {
            font-size: 23px;
            margin: 27px 0 11px;
        }
        @include media(700) {
            font-size: 22px;
            margin: 25px 0 10px;
        }
        @include media(600) {
            font-size: 21px;
            margin: 23px 0 9px;
        }
        @include media(500) {
            font-size: 20px;
            margin: 21px 0 8px;
        }
        @include media(400) {
            font-size: 19px;
            margin: 19px 0 7px;
        }
    }
    &-city{
        color: rgba(147, 156, 176, 1);
        font-size: 25px;
        line-height: 1;
        @include media(900) {
            font-size: 24px;
        }
        @include media(800) {
            font-size: 23px;
        }
        @include media(700) {
            font-size: 22px;
        }
        @include media(600) {
            font-size: 21px;
        }
        @include media(500) {
            font-size: 20px;
        }
        @include media(400) {
            font-size: 19px;
        }
    }
    &-img{
        position: absolute;
        width: 119px;
        height: 119px;
        top: 46px;
        right: 20px;
        & img {
            width: 100%;
            height: 100%;
            @include media(600) {
            font-size: 32px;
        }
        }
    }
    &-right{
        padding: 40px 32px;
        position: relative;
        border-radius: 20px;
        box-shadow: 2px 5px 25px -3px rgba(180, 180, 180, 0.25);
        background: rgba(255, 255, 255, 0.47);
        max-width: 750px;
        width: 100%;
        overflow: hidden;
        display: flex;
        align-items: center;
        gap: 20px;
        @include media(800) {
            max-width: 600px;
            width: 100%;
        }
        @include media(700) {
            max-width: 500px;
            width: 100%;
        }
        @include media(530) {
            padding: 30px 22px;
            max-width: 400px;
            width: 100%;
        }
        @include media(450) {
            padding: 20px 12px;
        }
    }
    &-cloud{
        position: absolute;
        top: 0;
        right: 0;
    }
    &-info{
        position: relative;
        z-index: 1;
    }
    &-item{
        display: flex;
        align-items: center;
        gap: 20px;
        & span{
            color: rgba(147, 156, 176, 1);
            font-size: 14px;
            line-height: 17px;
            @include media(530) {
                display: none;
            }
        }
    }
    &-icon{
        width: 38px;
        height: 38px;
        box-shadow: 1px 4px 10px -1px rgba(71, 147, 255, 0.2);
        background: rgba(255, 255, 255, 1);
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
    }
    &-items{
        display: flex;
        flex-direction: column;
        gap: 24px;
    }
    &-info{ 
        display: flex;
        flex-direction: column;
        gap: 46px;
        @include media(530) {
            gap: 47px;
        }
        @include media(405) {
            gap: 44px;
        }
        & p{
            color: rgba(0, 0, 0, 1);
            font-size: 14px;
            line-height: 17px;
        }
    }
}
</style>