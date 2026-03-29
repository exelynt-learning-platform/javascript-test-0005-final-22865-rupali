# javascript-test-0005-final-22865-rupali
Final Project Assignment - This repository contains the complete final project code and documentation.

let num = 1;
let rows = 5;

for (let i = 1; i <= rows; i++) {
    let line = "";
    
  for (let j = 1; j <= i; j++) {
        line += num + " ";
        num++;
    }
    
  console.log(line);
}
