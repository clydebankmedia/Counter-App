# Solution Code - Counter App

<details>
<summary> Step 1 Solution - Select DOM Elements</summary>
JavaScript - script.js

```jsx
// STEP 1
const counterDisplay = document.getElementById('counter-display');
const incrementBtn = document.getElementById('increment-btn');
const decrementBtn = document.getElementById('decrement-btn');
const resetBtn = document.getElementById('reset-btn');
```
</details>

<details>
<summary>Step 2 Solution – Create a Counter Variable </summary>
JavaScript - script.js

```jsx
// STEP 2
let count = 0;
counterDisplay.textContent = count;
```

</details>  


<details>
<summary>Step 3 Solution – Increment the Counter</summary>
JavaScript - script.js

```jsx
// STEP 3
function incrementCounter() {
    count += 1;
    counterDisplay.textContent = count;
}

incrementBtn.addEventListener('click', incrementCounter);
```
</details>   


<details>

<summary> Step 4 Solution – Decrement the Counter with a Limit</summary>
JavaScript - script.js

```jsx
// STEP 4
function decrementCounter() {
    if (count > 0) {
        count -= 1;
        counterDisplay.textContent = count;
    }
}

decrementBtn.addEventListener('click', decrementCounter);
```
</details>   


<details>

<summary> Step 5 Solution – Reset the Counter</summary>
JavaScript - script.js

```jsx
// STEP 5
function resetCounter() {
    count = 0;
    counterDisplay.textContent = count;
}

resetBtn.addEventListener('click', resetCounter);
```
</details>   


<details>

<summary> Step 6 Solution – (Optional) Add a Visual Threshold Effect</summary>
JavaScript - script.js

```jsx
// STEP 6 additions inside functions
if (count >= 10) {
    counterDisplay.classList.add('high-value');
}
if (count < 10) {
    counterDisplay.classList.remove('high-value');
}
```
</details>   


<details>
<summary>Final Solution</summary>
JavaScript - script.js

```jsx
// SOLUTION CODE - Complete JavaScript implementation

// STEP 1: Select DOM Elements
const counterDisplay = document.getElementById("counter-display");
const incrementBtn = document.getElementById("increment-btn");
const decrementBtn = document.getElementById("decrement-btn");
const resetBtn = document.getElementById("reset-btn");

// STEP 2: Create a Counter Variable
let count = 0;
counterDisplay.textContent = count;

// STEP 3: Increment the Counter
function incrementCounter() {
    count += 1;
    counterDisplay.textContent = count;

    // STEP 6: Add a Visual Threshold Effect
    if (count >= 10) {
        counterDisplay.classList.add("high-value");
    }
}

incrementBtn.addEventListener("click", incrementCounter);

// STEP 4: Decrement the Counter with a Limit
function decrementCounter() {
    if (count > 0) {
        count -= 1;
        counterDisplay.textContent = count;

        // STEP 6: Remove visual effect when dropping below 10
        if (count < 10) {
            counterDisplay.classList.remove("high-value");
        }
    }
}

decrementBtn.addEventListener("click", decrementCounter);

// STEP 5: Reset the Counter
function resetCounter() {
    count = 0;
    counterDisplay.textContent = count;

    // STEP 6: Remove visual effect when resetting
    counterDisplay.classList.remove("high-value");
}

resetBtn.addEventListener("click", resetCounter);

```
</details>