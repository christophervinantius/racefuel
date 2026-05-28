<script lang="ts">
  import '@fontsource-variable/google-sans';

  let fuelCarried: number = $state(0)
  let fuelPerLap: number = $state(0)
  let raceTimeValue: number = $state(0)
  let shownRaceTimeValue: string = $state('')
  let averageLapTime: number | null = $state(null)
  let shownAverageLapTime: string = $state('')
  let outputMode: string = $state('fuelCarried')
  let calculationMode: string = $state('normal')
  let estimatedLaps: number = $state(0)

  let parseInput = (value: number | string | null) => {
    if (!value) return 0

    if (typeof value === 'number') return parseFloat(String(value)) || 0

    if (value.includes(':')) {
        let [minutes, seconds] = value.split(':').map(Number)
        return (minutes * 60) + seconds
    } else {
        return parseFloat(value) || 0
    }
  }

  let roundByMode = (value: number) => {
    if (calculationMode === 'conservative') return Math.ceil(value)
    if (calculationMode === 'aggressive') return Math.floor(value)
    return Math.round(value * 100) / 100
  }

  let roundLaps = (value: number) => {
    return Math.round(value * 100) / 100
  }

  let formatMinutesToTime = (minutes: number) => {
    if (!minutes) return '0 minutes'
    const totalSeconds = Number(((minutes * 60) + Number.EPSILON).toFixed(2))
    let hours = Math.floor(totalSeconds / 3600)
    let remainingSeconds = totalSeconds - (hours * 3600)
    let mins = Math.floor(remainingSeconds / 60)
    let secs = Number((remainingSeconds - (mins * 60)).toFixed(2))

    if (secs >= 60) {
      mins += 1
      secs = 0
    }
    if (mins >= 60) {
      hours += 1
      mins = 0
    }

    return `${hours === 0 ? "" : hours} ${hours === 0 ? "" : hours === 1 ? "hour" : "hours"} ${mins === 0 ? "" : mins} ${mins === 0 ? "" : mins === 1 ? "minute" : "minutes"} ${secs === 0 ? "" : secs} ${secs === 0 ? "" : secs === 1 ? "second" : "seconds"}`
  }

  let formatSecondsToTime = (seconds: number) => {
    if (!seconds) return '0 seconds'
    let mins = Math.floor(seconds / 60)
    let secs = Number(((seconds - mins * 60) + Number.EPSILON).toFixed(2))
    if (secs >= 60) {
      mins += 1
      secs = 0
    }
    return `${mins === 0 ? "" : mins} ${mins === 0 ? "" : mins === 1 ? "minute" : "minutes"} ${secs === 0 ? "" : secs} ${secs === 0 ? "" : secs === 1 ? "second" : "seconds"}`
  }

  let formatSecondsOnly = (seconds: number) => {
    if (!seconds) return '0 seconds'
    const normalizedSeconds = Number((seconds + Number.EPSILON).toFixed(2))
    return `${normalizedSeconds} seconds`
  }

  let raceTimeSeconds = $derived(raceTimeValue * 60)
  let averageLapTimeSeconds = $derived(parseInput(averageLapTime))

  let updateAverageLapTime = () => {
    const seconds = parseInput(averageLapTime)
    shownAverageLapTime = formatSecondsToTime(seconds)
  }

  $effect(() => {
      if(outputMode !== 'raceTime') return
      if(fuelCarried <= 0 || fuelPerLap <= 0 || averageLapTimeSeconds <= 0) return
      
      const minutes = roundByMode((fuelCarried / fuelPerLap) * averageLapTimeSeconds / 60)
      raceTimeValue = minutes
      shownRaceTimeValue = formatMinutesToTime(minutes)
      estimatedLaps = roundLaps(raceTimeSeconds / averageLapTimeSeconds)
  })

  $effect(() => {
      if(outputMode !== 'averageLapTime') return
      if(fuelPerLap <= 0 || raceTimeSeconds <= 0 || fuelCarried <= 0) return
      
      const seconds = roundByMode(raceTimeSeconds / (fuelCarried / fuelPerLap))
      averageLapTime = seconds
      shownAverageLapTime = formatSecondsToTime(seconds)
      estimatedLaps = roundLaps(raceTimeSeconds / seconds)
  })

  $effect(() => {
      if(outputMode !== 'fuelPerLap') return
      if(fuelCarried <= 0 || raceTimeSeconds <= 0 || averageLapTimeSeconds <= 0) return
      
      fuelPerLap = roundByMode((fuelCarried / raceTimeSeconds) * averageLapTimeSeconds)
      estimatedLaps = roundLaps(raceTimeSeconds / averageLapTimeSeconds)
  })

  $effect(() => {
      if(outputMode !== 'fuelCarried') return
      if(fuelPerLap <= 0 || raceTimeSeconds <= 0 || averageLapTimeSeconds <= 0) return
      
      fuelCarried = roundByMode((fuelPerLap * raceTimeSeconds) / averageLapTimeSeconds)
      estimatedLaps = roundLaps(raceTimeSeconds / averageLapTimeSeconds)
  })

</script>

<div class="min-h-screen bg-slate-900 px-4 py-4 sm:px-6 lg:px-8">
  <div class="mx-auto w-full max-w-6xl">
    <h1 class="py-4 text-center text-2xl font-bold sm:py-8 sm:text-4xl">Race Fuel</h1>
    <div class="flex flex-col gap-4 rounded-lg border-2 border-red-700 bg-slate-950 p-3 sm:p-4">
      <div class="flex w-full flex-col items-stretch gap-2 sm:items-start">
        <div class="text-base font-semibold sm:text-lg">Select Output Field</div>
        <div class="grid w-full grid-cols-2 gap-2 md:inline-flex md:w-auto md:btn-group md:p-0">
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (outputMode === 'raceTime' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { outputMode = 'raceTime' }}>Race Time</button>
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (outputMode === 'averageLapTime' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { outputMode = 'averageLapTime' }}>Average Lap Time</button>
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (outputMode === 'fuelCarried' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { outputMode = 'fuelCarried' }}>Fuel Carried</button>
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (outputMode === 'fuelPerLap' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { outputMode = 'fuelPerLap' }}>Fuel per Lap</button>
        </div>
      </div>
      <div class="flex w-full flex-col items-stretch gap-2 sm:items-start">
        <div class="text-base font-semibold sm:text-lg">Select Calculation Mode</div>
        <div class="grid w-full grid-cols-3 gap-2 md:inline-flex md:w-auto md:btn-group md:p-0">
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (calculationMode === 'conservative' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { calculationMode = 'conservative' }}>Conservative</button>
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (calculationMode === 'normal' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { calculationMode = 'normal' }}>Normal</button>
          <button type="button" class={'btn w-full text-sm md:w-auto md:text-base ' + (calculationMode === 'aggressive' ? 'bg-red-700' : 'bg-red-300 text-black')} onclick={() => { calculationMode = 'aggressive' }}>Aggressive</button>
        </div>
      </div>
      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 sm:gap-3 lg:grid-cols-4 lg:gap-2">
        <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Race Time</div>
        <div class="input-group field-outline grid-cols-[1fr_auto]">
          <input
            class="ig-input"
            type="number"
            bind:value={raceTimeValue}
            disabled={outputMode === 'raceTime'}
            min={1}
            step="any"
          />
          <span class="unit-suffix bg-red-700">minutes</span>
        </div>
        <span class="text-sm text-white sm:text-base">
          { shownRaceTimeValue }
        </span>
        <!-- <span class="text-sm text-white sm:text-base">
          { raceTimeSeconds !== 0 ? formatSecondsOnly(raceTimeSeconds) : "" }
        </span> -->
        </div>
        <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Average Lap Time</div>
        <div class="input-group field-outline">
          <input
            class="ig-input"
            type="text"
            bind:value={averageLapTime}
            disabled={outputMode === 'averageLapTime'}
            oninput={updateAverageLapTime}
            placeholder="mm:ss or seconds only"
          />
        </div>
        <span class="text-sm text-white sm:text-base">
          { shownAverageLapTime }
        </span>
        <!-- <span class="text-sm text-white sm:text-base">
          { averageLapTimeSeconds !== 0 ? formatSecondsOnly(averageLapTimeSeconds) : "" }
        </span> -->
        {#if estimatedLaps > 0}
          <span class="text-sm text-white sm:text-base">
            Estimated total of { estimatedLaps } laps
          </span>
        {/if}
      </div>
      <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Fuel Carried</div>
        <div class="input-group field-outline grid-cols-[1fr_auto]">
          <input
            class="ig-input"
            type="number"
            bind:value={fuelCarried}
            disabled={outputMode === 'fuelCarried'}
            min={0}
            step={0.01}
          />
          <span class="unit-suffix bg-red-700">liters</span>
        </div>
      </div>
      <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Fuel per Lap</div>
        <div class="input-group field-outline grid-cols-[1fr_auto]">
          <input
            class="ig-input"
            type="number"
            bind:value={fuelPerLap}
            disabled={outputMode === 'fuelPerLap'}
            min={0}
            step={0.01}
          />
          <span class="unit-suffix bg-red-700">liters</span>
        </div>
      </div>
      </div>
    </div>
  </div>
</div>
