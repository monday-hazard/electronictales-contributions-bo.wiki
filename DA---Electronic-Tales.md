## Typographie

.neon {
  text-shadow: rgb(0, 225, 255) 0px 0px 0.4em, rgb(0, 225, 255) 0px 0px 0.8em,
    rgb(0, 255, 255) 0px 0px 1.6rem;
}

## Couleurs

## CSS - Animations

- Animation pour titre néon:

.flicker {
  animation: flicker 6s infinite;
}

@keyframes flicker {
  0%,
  31%,
  38%,
  56%,
  100% {
    text-shadow: rgb(0, 225, 255) 0px 0px 0.4em, rgb(0, 225, 255) 0px 0px 0.8em,
      rgb(0, 255, 255) 0px 0px 1.6rem;
  }
  30%,
  37%,
  55% {
    text-shadow: none;
  }
}