To customize the Bonsai headers in a CSV file so they don't end up the default "Item1", "Item2", etc, use the "Expression transform" node.  
<img width="353" height="188" alt="image" src="https://github.com/user-attachments/assets/12de11e3-c48b-446f-8913-0d74cffc5d15" />  


Add the node between the Zip node and the CsvWriter node.  Click on the Expression Transform node and a dialog window will pop up.  Enter in this format:

> new(Item1 as Seconds,  
>      Item2 as Digital,  
>      Item3 as X,  
>      Item4 as Y)

<img width="512" height="364" alt="image" src="https://github.com/user-attachments/assets/de2de231-7c5a-45da-9d76-c51d5b8b09dd" />
