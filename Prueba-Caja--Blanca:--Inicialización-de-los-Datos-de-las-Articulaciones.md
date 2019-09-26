```csharp
private void Start() {
        switch(angleWay){
            case AngleAxis.X:
                JointTextBox.text = this.gameObject.transform.eulerAngles.x.ToString("F2");
                break;
            case AngleAxis.Y:
                JointTextBox.text = this.gameObject.transform.eulerAngles.y.ToString("F2");
                break;
            case AngleAxis.Z:
                JointTextBox.text = this.gameObject.transform.eulerAngles.z.ToString("F2");
                break;
            default:
                break;
        }
        JointTextBox.text = initAngle.ToString("F2");
    }
```
![Grafo](https://github.com/MDR-EMT/CC55-MitsubishiVoicedArm/blob/master/CajaBlanca/CajaBlanca_TP.png?raw=true)

V (G) = 3 nodos predicado + 1 = 4

Caminos únicos:
1.	1-2-8
2.	1-3-4-8
3.	1-3-5-6-8
4.	1-3-5-7-8

Casos de Prueba:

1.	El eje de rotación es X, y se escribe el ángulo en ángulos Euler en su respectivo textbox como cadena de texto.
2.	El eje de rotación es Y, y se escribe el ángulo en ángulos Euler en su respectivo textbox como cadena de texto.
3.	El eje de rotación es Z, y se escribe el ángulo en ángulos Euler en su respectivo textbox como cadena de texto.
4.	Es el caso por defecto, se escribe el ángulo inicial en el textbox como cadena de texto.
