```csharp   
    public void ExportText(){
        if(textScript.TextBox.text.Length == 0 && textScript.PosTextBox.text.Length == 0) {return;}
        
        string pathEjecucion = Application.dataPath + "/Ejecución_"+timesGeneralText+".txt";
        string pathPos = Application.dataPath + "/Posn_"+timesPosText+".txt";
        if(!File.Exists(pathEjecucion)){
            File.WriteAllText(pathEjecucion,"\n");
            timesGeneralText++;
        }
        File.AppendAllText(pathEjecucion,textScript.TextBox.text);
        if(!File.Exists(pathPos)){
            File.WriteAllText(pathPos,"\n");
            timesPosText++;
        }
        Debug.Log("Data exported");
        File.AppendAllText(pathPos,textScript.PosTextBox.text);
    }
```
![Grafo](https://github.com/MDR-EMT/CC55-MitsubishiVoicedArm/blob/master/CajaBlanca/CajaBlanca_ExportText.png?raw=true)


