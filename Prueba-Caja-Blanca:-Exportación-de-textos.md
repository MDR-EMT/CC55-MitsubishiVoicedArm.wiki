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

Complejidad Ciclomática:
V(G) = Aristas - Nodos + 2
V(G) = 11 - 8 + 2 = 5 

Caminos únicos:
1. 1-2-3-4-5-6
2. 1-2-3-4-6
3. 1-2-4-5-6
4. 1-2-4-6
5. 1-6

Casos de Prueba:
1. Los 2 TextBox tienen contenido, crea el archivo FileEjecucion y lo escribe, crea el archivo FilePos y lo escribe.
2. Los 2 TextBox tienen contenido, crea el archivo FileEjecucion y lo escribe, sobrescribe en el FilePos existente.
3. Los 2 TextBox tienen contenido, sobrescribe en el FileEjecucion existente, crea el archivo FilePos.
4. Los 2 TextBox tienen contenido, sobrescribe en el FileEjecucion existente, sobrescribe en el FilePos existente.
5. El textBox o PosTextBox no tienen contenido.

