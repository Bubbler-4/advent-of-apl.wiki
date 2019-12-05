The code is split into several Acre projects:

* `AoC20xx`: projects for solutions and test cases for AoC problems, classified into each year
  * `AoC20xx.Pxxy`: Solution to day `xx`, part `y` (which is "S" for silver and "G" for gold, respectively)
  * `AoC20xx.PxxyTest`: A function that checks sample test cases, and then runs on the challenge input
* `Util`: a project to collect possibly reusable non-trivial parts of the code.
  * Includes the functions `Assert` and `ReadFile` for testing the code
  * More to come!