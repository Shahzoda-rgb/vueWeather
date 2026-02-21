<template>
  <Transition name="modal">
    <div v-if="Open" class="modal-backdrop" @click.self="close">
        <div class="modal-content">
          <button class="close" @click="close">
            <img src="@/assets/img/close.svg" alt="">
          </button>
          <div class="modal_rightleft">
            <div class="modal_left">
              <div>
                <p class="modal-degree">{{ Math.round(getSelectedDay.temp.day) }}°</p>
                <p class="modal-today">{{ weekDay }}</p>
              </div>
              <div>
                <img src="@/assets/img/sun.svg" alt="" v-if="description === 'ясно'">
                <img src="@/assets/img/haze.png" alt="" v-else-if="description === 'мгла'">
                <img src="@/assets/img/fog.png" alt="" v-else-if="description === 'туман'">
                <img src="@/assets/img/fog.png" alt="" v-else-if="description === 'дым'">
                <img src="@/assets/img/pasmurno.svg" alt="" v-else-if="description === 'пасмурно'">
                <img src="@/assets/img/clouds.png" alt="" v-else-if="description === 'облачно'">
                <img src="@/assets/img/partly-cloudy-sun.png" alt="" v-else-if="description === 'небольшая облачность'">
                <img src="@/assets/img/partly-cloudy-sun.png" alt="" v-else-if="description === 'переменная облачность'">
                <img src="@/assets/img/partly-cloudy.png" alt="" v-else-if="description === 'облачно с прояснениями'">
                <img src="@/assets/img/storm.png" alt="" v-else-if="description === 'гроза'">
                <img src="@/assets/img/rainy-storm.png" alt="" v-else-if="description === 'гроза с дождем'">
                <img src="@/assets/img/rain.png" alt="" v-else-if="description === 'дождь'">
                <img src="@/assets/img/rain.png" alt="" v-else-if="description === 'небольшой дождь'">
                <img src="@/assets/img/rain.png" alt="" v-else-if="description === 'небольшая морось'">
                <img src="@/assets/img/small-snow.png" alt="" v-else-if="description === 'небольшой снег'">
                <img src="@/assets/img/small-snow.png" alt="" v-else-if="description === 'небольшой снегопад'">
                <img src="@/assets/img/snow.png" alt="" v-else-if="description === 'снег'">
                <img src="@/assets/img/rainsnow.png" alt="" v-else-if="description === 'снег с дождём'">
                <img src="@/assets/img/clouds.png" alt="" v-else>
              </div>
              <div>
                <p class="modal-time">Время: {{ time }}</p>
                <p class="modal__content-city">Город: {{ getFullWeather.name }}</p>
              </div>
            </div>
            <div class="modal_right">
              <div class="main__content-items">
                <div class="main__content-item">
                  <div class="main__content-icon">
                    <img src="@/assets/img/temp.svg" alt="" />
                  </div>
                  <span>Температура</span>
                </div>
                <div class="main__content-item">
                  <div class="main__content-icon">
                    <img src="@/assets/img/pressure.svg" alt="" />
                  </div>
                  <span>Давление</span>
                </div>
                <div class="main__content-item">
                  <div class="main__content-icon">
                    <img src="@/assets/img/osadki.svg" alt="" />
                  </div>
                  <span>Осадки</span>
                </div>
                <div class="main__content-item">
                  <div class="main__content-icon">
                    <img src="@/assets/img/wind.svg" alt="" />
                  </div>
                  <span>Ветер</span>
                </div>
              </div>
              <div class="main__content-info">
                <p>{{ Math.round(getSelectedDay.temp.day) }}° - ощущается как {{ Math.round(getSelectedDay.feels_like.day) }}°</p>
                <p>{{ getSelectedDay.pressure }} мм ртутного столба - {{ (() => {
                  const p = this.getSelectedDay.pressure 
                  if (p > 1014) return 'Высокое'
                  if (p >= 1000) return 'Нормальное'
                  return 'Низкое'})() }}
                </p>
                <p>{{ getSelectedDay.weather[0].main }}</p>
                <p>{{ Math.round(getSelectedDay.wind_speed) }} м/с {{(() => {
                    const dirs = ["Север","Северо-восток","Восток","Юго-восток","Юг","Юго-запад","Запад","Северо-запад"];
                    return dirs[Math.round((getSelectedDay.wind_deg + 22.5)/45) % 8];})()}} - 
                    {{ getSelectedDay.wind_speed < 3 ? "легкий" : getSelectedDay.wind_speed < 7 ? "средний" : "сильный" }} ветер
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
  </Transition>
</template>

<script>
import { Transition } from "vue";
import { mapGetters } from "vuex";
import moment from "moment-timezone";
import unix from "@/timestamp";

export default {
  computed: {
    ...mapGetters(['getFullWeather', 'getSelectedDay']),
    Open() {
      return this.$store.state.openModal;
    },
    time() {
      return moment().tz(this.getFullWeather.timezone).format('HH:mm')
    },
    description() {
      return this.getSelectedDay?.weather[0].description || ''
    },
    weekDay() {
      if (!this.getSelectedDay) return ''
      const day = unix(this.getSelectedDay.dt, 'weekday')
      return day.charAt(0).toUpperCase() + day.slice(1)
    }
  },
  methods: {
    close() {
      this.$store.commit("Closemodal");
    },
  },
};
</script>

<style lang="scss">
@import "@/assets/style/main.scss";
@import "@/assets/style/fonts.scss";

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.35);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.modal-content {
  width: 750px;
  height: 300px;
  border-radius: 20px;
  box-shadow: 2px 5px 25px -3px rgba(180, 180, 180, 0.25);
  background: rgba(255, 255, 255, 1);
  display: flex;
  flex-direction: column;
  @include media(800) {
    width: 450px;
    height: 420px;
  }
  @include media(530) {
    width: 400px;
  }
  @include media(450) {
    width: 350px;
  }
  @include media(400) {
    width: 320px;
  }
  @include media(360) {
    width: 300px;
  }
  @include media(330) {
    width: 280px;
  }
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.5s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  transform: scale(1.4);
  opacity: 0;
}

.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: transform 0.5s ease, opacity 0.5s ease;
}

.modal-enter-to .modal-content {
  transform: scale(1);
  opacity: 1;
}

.close {
  margin: 20px 20px 0 0;
  display: flex;
  justify-content: flex-end;
}

.close img {
  width: 25px;
  height: 25px;
}

.modal_rightleft {
    display: flex;
    gap: 70px;
    padding: 0 27px;
    @include media(800) {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }
}

.modal_left {
  @include media(800) {
    display: flex;
    justify-content: space-around;
    align-items: center;
  }
}

.modal_right {
  display: flex;
  gap: 20px;
}

.main__content-items {
  z-index: 1;
  @include media(450) {
    gap: 30px;
  }
}

.main__content-info {
    margin-top: 10px;
}

.modal-degree {
  width: 82px;
  height: 59px;
  color: rgba(71, 147, 255, 1);
  font-size: 60px;
  font-weight: 500;
  line-height: 73px;
}

.modal-today {
  width: 82px;
  height: 30px;
  color: rgba(0, 0, 0, 1);
  font-size: 25px;
  font-weight: 400;
  line-height: 30px;
  margin-top: 10px;
}

.modal_left img {
  width: 53px;
  height: 53px;
  margin: 15px 0;
  @include media(800) {
    padding: 5px;
  }
}

.modal-time {
  color: rgba(147, 156, 176, 1);
  font-size: 15px;
  font-weight: 400;
  line-height: 18px;
}

.modal__content-city {
  color: rgba(147, 156, 176, 1);
  font-size: 15px;
  font-weight: 400;
  line-height: 18px;
}
</style>