Since minimax-Q player has a considerable computational cost, the tests were divided into two separated groups: with and without minimax-Q.

Analysis were made with the results without minimax-Q to choose the best parameters for other players (a notebook with the analysis can be seen [here](https://github.com/DanielKneipp/StarcraftNash/blob/tests/results/analysis/Result%20Analysis.ipynb)). 

The best configuration for minimax-Q was found afterwards. The values 0.1, 0.2 and 0.3 were tested to be the $\alpha$ of minimax-Q. The file with the results can be downloaded [here](https://github.com/DanielKneipp/StarcraftNash/blob/tests/results/analysis/minimaxq/minimax_avrg_winrate.xlsx).