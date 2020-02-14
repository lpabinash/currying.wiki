Props:
A parent component can pass on whatever data it wants to its children as props, but the child component cannot modify its props. But still if one tries to update the value of props he/she will get an error saying "Cannot assign to read-only".However,callback functions can also be passed, which can be executed inside the child to initiate an update.

State:
State, on the other hand, is an object that is owned by the component where it is declared. Its scope is limited to the current component. A component can initialize its state and update it whenever necessary. The state of the parent component usually ends up being props of the child component. When the state is passed out of the current scope, we refer to it as a prop.  