<script lang="ts">
  import '@fontsource-variable/google-sans';

  let fuelCarried: number = $state(0)
  let fuelPerLap: number = $state(0)
  let raceTimeValue: number = $state(0)
  let shownRaceTimeValue: string = $state('')
  let averageLapTime: number | null = $state(null)
  let shownAverageLapTime: string = $state('')
  let outputMode: string = $state('raceTime')
  let estimatedLaps: number = $state(0)

  let parseInput = (value: number | string) => {
    if (!value) return 0

    if (typeof value === 'number') return parseInt(value) || 0

    if (value.includes(':')) {
        let [minutes, seconds] = value.split(':').map(Number)
        return (minutes * 60) + seconds
    } else {
        return parseInt(value) || 0
    }
  }

  let formatMinutesToTime = (minutes: number) => {
    if (!minutes) return '0 minutes'
    let hours = Math.floor(minutes / 60)
    let mins = minutes % 60
    return `${hours === 0 ? "" : hours} ${hours === 0 ? "" : hours === 1 ? "hour" : "hours"} ${mins === 0 ? "" : mins} ${mins === 0 ? "" : mins === 1 ? "minute" : "minutes"}`
  }

  let formatSecondsToTime = (seconds: number) => {
    if (!seconds) return '0 seconds'
    let mins = Math.floor(seconds / 60)
    let secs = seconds % 60
    return `${mins === 0 ? "" : mins} ${mins === 0 ? "" : mins === 1 ? "minute" : "minutes"} ${secs === 0 ? "" : secs} ${secs === 0 ? "" : secs === 1 ? "second" : "seconds"}`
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
      
      const minutes = Math.floor((fuelCarried / fuelPerLap) * averageLapTimeSeconds / 60)
      raceTimeValue = minutes
      shownRaceTimeValue = formatMinutesToTime(minutes)
      estimatedLaps = Math.floor(raceTimeSeconds / averageLapTimeSeconds)
  })

  $effect(() => {
      if(outputMode !== 'averageLapTime') return
      if(fuelPerLap <= 0 || raceTimeSeconds <= 0 || fuelCarried <= 0) return
      
      const seconds = Math.ceil(raceTimeSeconds / (fuelCarried / fuelPerLap))
      averageLapTime = seconds
      shownAverageLapTime = formatSecondsToTime(seconds)
      estimatedLaps = Math.floor(raceTimeSeconds / seconds)
  })

  $effect(() => {
      if(outputMode !== 'fuelPerLap') return
      if(fuelCarried <= 0 || raceTimeSeconds <= 0 || averageLapTimeSeconds <= 0) return
      
      fuelPerLap = parseFloat(((fuelCarried / raceTimeSeconds) * averageLapTimeSeconds).toFixed(2))
      estimatedLaps = Math.floor(raceTimeSeconds / averageLapTimeSeconds)
  })

  $effect(() => {
      if(outputMode !== 'fuelCarried') return
      if(fuelPerLap <= 0 || raceTimeSeconds <= 0 || averageLapTimeSeconds <= 0) return
      
      fuelCarried = parseFloat(((fuelPerLap * raceTimeSeconds) / averageLapTimeSeconds).toFixed(2))
      estimatedLaps = Math.floor(raceTimeSeconds / averageLapTimeSeconds)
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
      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 sm:gap-3 lg:grid-cols-4 lg:gap-2">
        <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Race Time</div>
        <div class="input-group grid-cols-[1fr_auto] border-2 border-red-700">
          <input
            class="ig-input"
            type="number"
            bind:value={raceTimeValue}
            disabled={outputMode === 'raceTime'}
            min={1}
            step={1}
          />
          <span class="ig-cell shrink-0 whitespace-nowrap bg-red-700 text-sm">minutes</span>
        </div>
        <span class="text-sm text-white sm:text-base">
          { shownRaceTimeValue }
        </span>
        </div>
        <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Average Lap Time</div>
        <div class="input-group border-2 border-red-700">
          <input
            class="ig-input"
            type="text"
            bind:value={averageLapTime}
            disabled={outputMode === 'averageLapTime'}
            oninput={updateAverageLapTime}
            placeholder="mm:ss or seconds"
          />
        </div>
        <span class="text-sm text-white sm:text-base">
          { shownAverageLapTime }
        </span>
        {#if estimatedLaps > 0}
          <span class="text-sm text-white sm:text-base">
            Estimated total of { estimatedLaps } laps
          </span>
        {/if}
      </div>
      <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Fuel Carried</div>
        <div class="input-group grid-cols-[1fr_auto] border-2 border-red-700">
          <input
            class="ig-input"
            type="number"
            bind:value={fuelCarried}
            disabled={outputMode === 'fuelCarried'}
            min={0}
            step={0.01}
          />
          <span class="ig-cell shrink-0 whitespace-nowrap bg-red-700 text-sm">liters</span>
        </div>
      </div>
      <div class="flex min-w-0 flex-col gap-1">
        <div class="text-base font-semibold sm:text-lg">Fuel per Lap</div>
        <div class="input-group grid-cols-[1fr_auto] border-2 border-red-700">
          <input
            class="ig-input"
            type="number"
            bind:value={fuelPerLap}
            disabled={outputMode === 'fuelPerLap'}
            min={0}
            step={0.01}
          />
          <span class="ig-cell shrink-0 whitespace-nowrap bg-red-700 text-sm">liters</span>
        </div>
      </div>
      </div>
    </div>
  </div>
</div>
