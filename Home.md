##Nonogram Solver in Go##

I love puzzle games and in particular I enjoy solving nonograms. I decided to code a nonogram solver in Go for a few reasons.

- There are many methods that help solve a nonogram puzzle. In harder puzzles all of them have to be utilized to solve the nonogram puzzle. Since Go is great at running many tasks at once, there can potentially have a Go thread running each of the solving methods concurrently.
- There are only two other solvers written in Go that are hosted publicly on Github. Both of these solvers only run locally on a computer. I want to make a solver that runs in the browser and that is a RESTful API.