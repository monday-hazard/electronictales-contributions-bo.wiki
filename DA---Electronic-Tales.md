## Typographie

Basic text: 'Montserrat', sans-serif;

Titles (h2, h3): 
  font-family: 'Dosis', sans-serif;
  text-transform: uppercase;
  font-weight: 400;

.neon {
  text-shadow: rgb(0, 225, 255) 0px 0px 0.4em, rgb(0, 225, 255) 0px 0px 0.8em,
    rgb(0, 255, 255) 0px 0px 1.6rem;
}

## Couleurs

- Body background : #121212
- Card background : #242424
- Text default color : #e9e9e9
- Pink: #ec567c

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

## Elements

.basic-button {
  border-radius: 2rem;
  background-color: #ec567c;
  font-weight: 800;
  color: #e9e9e9;
  padding: 1rem;
  margin: 1em 0;
  width: 70%;
  text-align: center;
}

.border-shadow {
  box-shadow: 0.6rem 0.6rem 1rem 0.5rem rgb(0 0 0 / 41%);
}

.border-shadow-with-border {
  border: 1px solid #5a5959;
  box-shadow: 0.6rem 0.6rem 1rem 0.5rem rgb(0 0 0 / 41%);
}