When implementing the input system, we made compatibility for all inputs, this keyboard event can be implemented very simply.
[Input system design](https://github.com/oasis-engine/engine/wiki/Input-system-design)
![image](https://user-images.githubusercontent.com/7768919/155915779-7d7fed96-1a1e-48b5-9340-cec7bd75cf80.png)

# API Design
```ts
class Script
{
    .......
   
    /**
     * Called when the keyboard is pressed.
     */
    onKeyDown(key:KeyEvent): void {}
  
    /**
     * Called when the keyboard is up.
     */
    onKeyUp(key:KeyEvent): void {}
   
   ......
}

/**
 * Input Manager.
 */
export class InputManager {

   // Whether the button is being held down.
   getKey(key:KeyCode | string): Boolean {}

   // Whether the current frame triggers a key press.
   getKeyDown(key:KeyCode | string): Boolean {}

   // Whether the current frame triggers a key Up.
   getKeyUp(key:KeyCode | string): Boolean {}
}

/**
 * Description of key information.
 */
export class Key {
    key: string;
    code: string;
    codeNumber: KeyCode;
}

/**
 * The number of the code in the keyboard event.
 */
export enum KeyCode {
     //...
}
```