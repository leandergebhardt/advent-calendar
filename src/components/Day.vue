<template>
  <div class="day-page">
    <slot name="back">
      <back-to-calendar :year="year" />
    </slot>
    <h1 class="headline">
      {{ date.format('DD. MMMM') }}
    </h1>
    <main
      class="page-content"
      v-if="isAllowedToView"
    >
      <slot
        name="page-content"
        class="page-content"
      />
    </main>
    <main v-else>
      <div class="page-content">
        <h2>Nicht mogeln!</h2>
        <p class="center">
          Du musst dich wohl noch ein wenig gedulden ;-)
        </p>
      </div>
    </main>
  </div>
</template>

<script>
import Moment from 'moment'
import 'moment/locale/de'
import BackToCalendar from "@/components/BackToCalendar";

Moment.locale('de')

export default {
  name: 'Day',
  props: ['day'],
  components: {
    BackToCalendar
  },
  computed: {
    date: function () {
      return new Moment(this.day, 'DD.MM.YYYY')
    },
    now: function () {
      return new Moment()
    },
    isAllowedToView: function () {
      // return true
      return this.date <= this.now
    },
    year: function () {
      return this.date.format('YYYY')
    }
  }
}
</script>

<style lang="scss">
.day-page {
  width: 100%;
  min-height: 100dvh;
  overflow-x: hidden;
  padding:
    env(safe-area-inset-top)
    env(safe-area-inset-right)
    env(safe-area-inset-bottom)
    env(safe-area-inset-left);

  .headline {
    width: 100%;
    max-width: 600px;
    margin-right: auto;
    margin-left: auto;
  }
}

.page-content {
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
  flex-flow: column;
  text-align: center;

  background: rgba(#000, 0.3);
  border-radius: 12px;
  padding: clamp(12px, 4vw, 25px);
  overflow-wrap: anywhere;
}

.page-content video {
  max-width: 600px;
}

.small-video {
  display: flex;
  justify-content: center;
  max-width: 100%;

  video {
    width: 100%;
    max-height: 75vh;
  }
}

img.thumbnail {
  max-height: 100px;
  width: auto;
}

.big {
  max-width: 600px;
  width: 100%;
}

.img {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 100%;
  max-height: 72vh;
  object-fit: contain;
}

p.center {
  text-align: center;
}

@media screen and (max-width: 412px) {
  .day-page .headline {
    font-size: clamp(1.75rem, 8vw, 2rem);
    margin: 20px auto;
  }

  .page-content {
    border-radius: 8px;
  }

  .link-back {
    min-height: 44px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .day-page,
  .page-content,
  .link-back {
    scroll-behavior: auto;
  }
}
</style>
