# Linear Regression

Problem Statement
```
Prepare a marketing plan for a car company
```

Factors
```
Manufacturer of the car
Model of the car
Engine size of the car
Horsepower of the car
```

```
Making a market plan -> Recommend which info of the car to highlight --> To make the most of sales
```

1. Is there a relationship between info of the car and sales?
2. How strong is the relationship between info of the car and sales?
3. Which info contributes to sales?
4. How accurately can we estimate the effect of each info on sales?
5. How accurately can we predict the sales?
6. Is the relationship linear?

### Geometrical Understanding : building a regression

Linearity: data can be represented on line graph, when x changes y changes with almost constant rate 

We try to find a straight line which best fits the data, so that we can make predictions.

### Why find best fit line?
To have predictions more close to real answer.

### How do we find this best fit line ?

First solution: we can use our drawing skills to draw best fit liine

Second solution: How this straight line formed mathematically ? y = mx + c

### How to find the best m and c?

1. Trial and error
2. Optimised approach

### How to see what works well?

Graphically and numerically


### Residual
Lets say for x = x1 we have the following:
y1' model predicted value
y1  ground truth

residual = y1' - y1 = e1

### Improving baseline

Mean of absolute of errors 
Mean of squares of errors

### Bit about relationship

```
Linear regression is stastical method that allows us to summarise data 
and study relationships between Quantitative (continuous) variables/features.
```

#### Deterministic Relationship
```
If relation between two variable can be defined in an equation then they are having deterministic relationship
Ex: F = 9/5 * C + 32
    C = 2 * pi * r
```


#### Statistical Relationship
```
When the relationship between two variables is not exact, we use statistical methods to approximate their relationship. 
The difference between actual observations and predicted values is called residual error.
```



