#USFruitImports
library(haven)
library(car)
fruitg<-"USFruitImport"
library(lubridate)
library(scales)
library(ggplot2)
USFruitImport$newm<-month(USFruitImport$Month,label=TRUE)
#Create the plot using ggplot
ggplot(data=USFruitImport, aes(x=newm, y=Millions, order(as.numeric(Month))))+ geom_point()
fimpg<-ggplot(data=USFruitImport, aes(x=newm, y=Millions))
fimpg+geom_point(aes(color=Country))+facet_wrap(~Year)+labs(title="US Fruit Imports", subtitle = "Top Ten Countries", y="Millions",x="Month")

