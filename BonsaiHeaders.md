To customize the Bonsai headers in a CSV file so they don't end up the default "Item1", "Item2", etc, use the "Expression transform" node.  

<img width="400" alt="image" src="https://github.com/user-attachments/assets/12de11e3-c48b-446f-8913-0d74cffc5d15" />  <p>


Add the node between the Zip node and the CsvWriter node.  Click on the Expression Transform node and a dialog window will pop up.  Enter in this format:

> new(Item1 as TotalSeconds,
> Item2 as ElapsedSeconds,
> Item3 as X,
> Item4 as Y,
> Item5 as DigitalOut)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/bd9167a4-f68e-4ad2-843a-689b6dd0544e" />