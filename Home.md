# BOM 


# Pin Map

`Pixel Pin = GPIO4`

User button (P12) is connected GPIO12, HIGH when pressed. Requires internal-pull down:

```
gpio.mode(12,gpio.INPUT)
gpio.write(12,gpio.LOW)
```

## Enclosure

### Layers 

*Starting from bottom*

- 3mm base
- 1.5mm PCB holding 
- 0.8mm shim 
- 3mm top 
- 0.4mm fascia

### Screws 

NO.2 X 5/16 POZI CSK TAPPING (approx 8mm)

[PTS part No: A7982020312](http://www.pts-uk.com/Products/000700240001/A7982020312)	
