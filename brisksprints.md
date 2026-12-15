setcps(132/60/4)
const d = p => p.bank("RolandTR909")
const kick   = d(s("bd*4")).gain(1)
const ghost  = d(s("~ ~ ~ bd ~ ~ ~ ~ ~ ~ bd ~ ~ ~ ~ bd")).gain(.65)          
const sync   = d(s("bd ~ ~ bd ~ ~ bd ~ ~ bd ~ ~ bd ~ ~ ~")).gain(1)          
const snare  = d(s("~ sd ~ sd")).gain(.95)                                    
const halfSn = d(s("~ ~ ~ ~ sd ~ ~ ~")).gain(1)                              
const clap   = d(s("~ cp ~ cp")).gain(.55)
const hatC   = d(s("hh*16")).gain("[.6 .3 .45 .3]*4")
const hatO   = d(s("~ oh ~ oh ~ oh ~ oh")).gain(.5)
const ride   = d(s("rd*8")).gain(.35)
const perc   = d(s("~ ~ rim ~ ~ rim ~ ~ ~ ~ rim ~ ~ rim ~ rim")).gain(.5)
const rim16  = d(s("rim*16")).gain("[.15 .35]*8")
const toms   = d(s("~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ lt ~ mt ht")).gain(.8)
const crash8 = d(s("<cr ~ ~ ~ ~ ~ ~ ~>")).gain(.7)
const crash4 = d(s("<cr ~ ~ ~>")).gain(.7)

const fill = stack(
  d(s("lt*2 mt*2 ht*2 [sd sd sd sd]")).gain(1),
  d(s("bd ~ ~ bd")).gain(.9),
  d(s("hh*16")).gain(.3)
)

const chords = "<[a3,c4,e4] [f3,a3,c4] [c4,e4,g4] [g3,b3,d4]>"
const roots  = "<a1 f1 c2 g1>"

const bass = stack(
  note(roots).struct("x ~ x x ~ x ~ x x ~ x x ~ x x ~")
    .s("sawtooth").lpf(sine.range(300,900).fast(2)).distort(.6).gain(.6),
  note(roots).s("sine").struct("x*4").gain(.8)
)
const gtr = note("<[a2,e3,a3] [f2,c3,f3] [c3,g3,c4] [g2,d3,g3]>")
  .struct("x x ~ x x ~ x x x ~ x x ~ x ~ x")
  .s("sawtooth").distort(2.5).lpf(2800).decay(.12).sustain(0).gain(.35)

const stab = note(chords).struct("x ~ ~ x ~ ~ x ~ x ~ ~ x ~ ~ x ~")
  .s("supersaw").lpf(4500).decay(.15).sustain(0).gain(.4).room(.2)

const pad = note(chords).s("sawtooth").attack(.4).release(1)
  .lpf(sine.range(500,2200).slow(8)).gain(.18).room(.8).size(.9)

const lead = note("<[e5 ~ a5 ~ g5 e5 ~ c5] [c5 ~ f5 ~ e5 c5 ~ a4] [e5 ~ g5 ~ e5 d5 ~ c5] [d5 ~ g5 ~ b5 a5 g5 d5]>")
  .s("supersaw").lpf(6000).release(.2).gain(.4)
  .delay(.3).delaytime(.1875).delayfeedback(.35).room(.3)

const leadHi = note("<[e6 ~ a6 ~ g6 e6 ~ c6] [c6 ~ f6 ~ e6 c6 ~ a5] [e6 ~ g6 ~ e6 d6 ~ c6] [d6 ~ g6 ~ b6 a6 g6 d6]>")
  .s("square").lpf(7000).decay(.12).sustain(.2).gain(.18).delay(.25).delaytime(.1875)

const arp = note(chords).arp("0 1 2 1 2 1 0 2").fast(2)
  .s("triangle").lpf(3500).decay(.1).sustain(0).gain(.25)

const riser = s("white").lpf(saw.range(300,9000).slow(8)).hpf(saw.range(100,3000).slow(8))
  .gain(saw.range(.05,.35).slow(8))

const intro = arrange(
  [4, stack(kick, hatC.gain(.6), pad, crash8)],
  [4, stack(kick, hatC, hatO, perc, pad, stab.gain(.25).lpf(1500), bass.gain(.5))]
)

const build = stack(
  arrange(
    [4, stack(kick, hatC, perc, snare.gain(.6), pad, stab)],
    [2, stack(kick, hatC, perc, d(s("sd*8")).gain(saw.range(.4,.9).slow(2)), stab, gtr.gain(.25))],
    [1, stack(kick, d(s("sd*16")).gain(saw.range(.5,1)), hatO, stab)],
    [1, stack(d(s("sd*32")).gain(saw.range(.6,1)), d(s("bd*8")).gain(.6), d(s("cr")).gain(.5).struct("x ~ ~ ~"))]
  ),
  riser
)

const drumsMain = stack(kick, ghost, snare, clap, hatC, hatO, perc, toms.gain(.0))
const drums8 = arrange([7, drumsMain], [1, fill])

const drop1 = stack(
  drums8, crash8,
  bass, gtr, stab, pad, lead
)

const variation = stack(
  arrange(
    [3, stack(sync, halfSn, clap.gain(.4), ride, rim16, hatO.gain(.3))],
    [1, stack(sync, snare, hatC, fill.gain(.7))],
    [3, stack(sync, halfSn, clap.gain(.4), ride, rim16, toms, hatO.gain(.3))],
    [1, fill]
  ),
  crash8,
  bass.gain(.9), gtr.gain(.3), pad.gain(1.3),
  lead.rev().gain(.3), arp
)

const drop2 = stack(
  drums8, ghost.gain(.4), rim16.gain(.7), ride.gain(.6), crash4,
  bass, gtr.gain(.45), stab, pad, lead, leadHi, arp.gain(.8),
  note(roots).add(12).s("sawtooth").lpf(1200).struct("~ x ~ x ~ x ~ x").gain(.15) // octave bass bounce
)

const outro = arrange(
  [2, stack(kick, ghost, snare, hatC, hatO, bass, pad, stab, crash8)],
  [2, stack(kick, hatC, hatO.gain(.4), bass.gain(.6), pad, lead.gain(.25))],
  [2, stack(kick.gain(.7), hatC.gain(.4), pad)],
  [2, stack(hatC.gain(.25), pad.gain(.8).lpf(900))]
)

arrange(
  [8,  intro],
  [8,  build],
  [16, drop1],
  [8,  variation],
  [16, drop2],
  [8,  outro]
)
