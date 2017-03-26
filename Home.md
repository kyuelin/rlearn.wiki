Welcome to the rlearn wiki!

Useful commands:

counts of unique values in all columns
> sapply(sat, function(x) length(unique(x)))

least square regression
> fit <- lm(sat[4] ~ sat[5])
> fit

