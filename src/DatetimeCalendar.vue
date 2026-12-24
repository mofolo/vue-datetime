<template>
  <div class="vdatetime-calendar">
    <div class="vdatetime-calendar__navigation">
      <div class="vdatetime-calendar__navigation--previous" @click="previousMonth">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 61.3 102.8">
          <path fill="none" stroke="#444" stroke-width="14" stroke-miterlimit="10" d="M56.3 97.8L9.9 51.4 56.3 5"/>
        </svg>
      </div>
      <div class="vdatetime-calendar__current--month">{{ monthName }} {{ newYear }}</div>
      <div class="vdatetime-calendar__navigation--next" @click="nextMonth">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 61.3 102.8">
          <path fill="none" stroke="#444" stroke-width="14" stroke-miterlimit="10" d="M56.3 97.8L9.9 51.4 56.3 5"/>
        </svg>
      </div>
    </div>
    <div class="vdatetime-calendar__month">
      <div class="vdatetime-calendar__month__weekday" v-for="weekday in weekdays">{{ weekday }}</div>
      <div class="vdatetime-calendar__month__day" v-for="day in days"
           :title="day.label" :aria-label="day.label"
           :class="day.classes" @click="selectDay(day)">
        <span><span :style="day.style">{{ day.number }}</span></span>
      </div>
    </div>
  </div>
</template>

<script>
import { DateTime } from 'luxon'
import { monthDayIsDisabled, monthDays, months, weekdays } from './util'

export default {
  props: {
    dayData: Object,
    dayColors: Array,
    dayLoading: Boolean,
    dayLabel: Function,
    year: {
      type: Number,
      required: true
    },
    month: {
      type: Number,
      required: true
    },
    day: {
      type: Number,
      default: null
    },
    disabled: {
      type: Array
    },
    minDate: {
      type: DateTime,
      default: null
    },
    maxDate: {
      type: DateTime,
      default: null
    },
    weekStart: {
      type: Number,
      default: 1
    }
  },

  data () {
    return {
      newDate: DateTime.fromObject({ year: this.year, month: this.month, zone: 'UTC' }),
      weekdays: weekdays(this.weekStart),
      months: months()
    }
  },

  computed: {
    newYear () {
      return this.newDate.year
    },
    newMonth () {
      return this.newDate.month
    },
    monthName () {
      return this.months[this.newMonth - 1]
    },
    monthKey () {
      return this.newDate.toFormat('yyyy-MM')
    },
    days () {
      return monthDays(this.newYear, this.newMonth, this.weekStart).map(number => {
        const selected = number && this.year === this.newYear && this.month === this.newMonth && this.day === number
        const disabled = !number || monthDayIsDisabled(this.minDate, this.maxDate, this.newYear, this.newMonth, number)
        const key = this.monthKey + '-' + (number < 10 ? '0' : '') + number
        const value = !disabled && !this.dayLoading && this.dayData ? this.dayData[key] : undefined
        const range = typeof value === 'number' && this.dayColors && this.dayColors.find(item =>
          value >= item.min && (item.max == null || value <= item.max))
        return {
          number,
          selected,
          disabled,
          classes: {
            'vdatetime-calendar__month__day--selected': selected,
            'vdatetime-calendar__month__day--disabled': disabled,
            'vdatetime-calendar__month__day--colored': !!range
          },
          label: !range ? null : (this.dayLabel ? this.dayLabel(key, value) : key + ': ' + value),
          style: range ? { backgroundImage: this.gradient(range, value) } : null
        }
      })
    }
  },

  watch: {
    monthKey: {
      immediate: true,
      handler (month) {
        this.$emit('month-change', month)
      }
    }
  },

  methods: {
    gradient (range, value) {
      if (!range.color) return 'none'
      const span = Math.max(1, (range.max == null ? range.min * 2 : range.max) - range.min)
      const intensity = 24 + Math.round(22 * Math.min(1, (value - range.min) / span))
      const tint = percent => 'color-mix(in srgb, ' + range.color + ' ' + percent + '%, white)'
      return 'linear-gradient(135deg, ' + tint(intensity - 12) + ', ' + tint(intensity + 12) + ')'
    },
    selectDay (day) {
      if (day.disabled) {
        return
      }

      this.$emit('change', this.newYear, this.newMonth, day.number)
    },
    previousMonth () {
      this.newDate = this.newDate.minus({ months: 1 })
    },
    nextMonth () {
      this.newDate = this.newDate.plus({ months: 1 })
    }
  }
}
</script>

<style>
.vdatetime-calendar__navigation,
.vdatetime-calendar__navigation * {
  box-sizing: border-box;
}

.vdatetime-calendar__navigation {
  position: relative;
  margin: 15px 0;
  padding: 0 30px;
  width: 100%;
}

.vdatetime-calendar__navigation--previous,
.vdatetime-calendar__navigation--next {
  position: absolute;
  top: 0;
  padding: 0 5px;
  width: 18px;
  cursor: pointer;

  & svg {
    width: 8px;
    height: 13px;

    & path {
      transition: stroke .3s;
    }
  }

  &:hover svg path {
    stroke: #888;
  }
}

.vdatetime-calendar__navigation--previous {
  left: 25px;
}

.vdatetime-calendar__navigation--next {
  right: 25px;
  transform: scaleX(-1);
}

.vdatetime-calendar__current--month {
  text-align: center;
  text-transform: capitalize;
}

.vdatetime-calendar__month {
  padding: 0 20px;
  transition: height .2s;
}

.vdatetime-calendar__month__weekday,
.vdatetime-calendar__month__day {
  display: inline-block;
  width: calc(100% / 7);
  line-height: 36px;
  text-align: center;
  font-size: 15px;
  font-weight: 300;
  cursor: pointer;

  & > span {
    display: block;
    width: 100%;
    position: relative;
    height: 0;
    padding: 0 0 100%;
    overflow: hidden;

    & > span {
      display: flex;
      justify-content: center;
      align-items: center;
      position: absolute;
      top: 0;
      right: 0;
      bottom: 0;
      left: 0;
      border: 0;
      border-radius: 50%;
      transition: background-color .3s, color .3s;
    }
  }
}

.vdatetime-calendar__month__weekday {
  font-weight: bold;
}

.vdatetime-calendar__month__day:hover > span > span {
  background: #eee;
}

.vdatetime-calendar__month__day--selected {
  & > span > span,
  &:hover > span > span {
    color: #fff;
    background: #3f51b5;
  }
}

.vdatetime-calendar__month__day--disabled {
  opacity: 0.4;
  cursor: default;

  &:hover > span > span {
    color: inherit;
    background: transparent;
  }
}

.vdatetime-calendar__month__day--colored > span > span {
  margin: 2px;
  color: #202631;
  background-color: transparent;
}

.vdatetime-calendar__month__day--colored.vdatetime-calendar__month__day--selected > span > span,
.vdatetime-calendar__month__day--colored:hover > span > span {
  background-color: transparent;
  box-shadow: inset 0 0 0 2px var(--vdatetime-outline, #3f51b5);
  color: #202631;
}
</style>
