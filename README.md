# Power-BI-dax-Practice-2-


# New Measures:-
1. Americas Shipments = CALCULATE([Shipment Count], locations[Region]= "Americas")  
2. Amount per Shipment = sum(sales[Amount]) / countrows(sales)
3. ApB = [Total Amount] / [Total Boxes]
4. ApB 2 = divide([Total Amount], [Total Boxes],"No boxes")
5. ApS 2 = [Total Amount] / [Shipment Count]
6. ApS Target Acheived 2 = if([ApS 2]>4800, "😀", "😓")   (window + . ) for take emojy
7. ApS Target Achieved? = if([ApS 2]>4800, "Yes", "No")
8. Bar Shipment % = DIVIDE([Bar Shipments], [Shipment Count])
9. Bar Shipments = CALCULATE([Shipment Count], products[Category] = "Bars")
10. Count of Products = countrows(products)
11. Count of Products (right) = DISTINCTCOUNT(sales[Product])
12. Friday Amount = CALCULATE([Total Amount], sales[Weekday]=6)
13. Friday Amount 2 = [Total Amount](sales[Weekday]=6)
14. LBS % = DIVIDE([Low Box Shipment Count], [Shipment Count])
15. Low Box Shipment Count = CALCULATE([Shipment Count], sales[Boxes]<50)
16. NZAU Sales Amount = 
    var nzAmount = CALCULATE([Total Amount], locations[Geo]="New Zealand")
    var auAmount = CALCULATE([Total Amount], locations[Geo]="Australia")
return
    nzAmount + auAmount
17. NZAUSales 2 = CALCULATE([Total Amount], locations[Geo] in {"New Zealand", "Australia"})
18. Shipment Count = COUNTROWS(sales)
19. Total Amount = sum(sales[Amount])
20. Total Boxes = sum(sales[Boxes])
21. Weekday = weekday(sales[Date])  (New Column
