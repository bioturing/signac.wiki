Welcome to the Signac Coding-style!

# File name
* Must be meaningful
* Ends with .R

GOOD: predict_ad_revenue.R <br>
BAD: foo.R

# Identifiers
* All lower case letters and words separated with dots (**variable.name**)
* Function names have initial capital letters and no dots (**FunctionName**) <br>
_Exception_: When creating a classed object, the function name (_constructor_) and class should match (e.g., _lm_).

# Line length
The maximum line length is 80 characters.

# Indentation
Tab: 4 spaces

Place spaces around all binary operators (`=`,`+`, `-`, `>`, etc.).
Exception: ** Spaces around `=`'s are  optional when passing parameters in a function call.**
Do not place a space before a comma, but always place one after a comma.

GOOD
```R
tab.prior <- table(df[df$days.from.opt < 0, "campaign.id"])
total <- sum(x[, 1])
total <- sum(x[1, ])
```
BAD
```R
tab.prior <- table(df[df$days.from.opt<0, "campaign.id"])  # Needs spaces around '<'
tab.prior <- table(df[df$days.from.opt < 0,"campaign.id"])  # Needs a space after the comma
tab.prior<- table(df[df$days.from.opt < 0, "campaign.id"])  # Needs a space before <-
tab.prior<-table(df[df$days.from.opt < 0, "campaign.id"])  # Needs spaces around <-
total <- sum(x[,1])  # Needs a space after the comma
total <- sum(x[ ,1])  # Needs a space after the comma, not before
```
Extra spacing (i.e., more than one space in a row) is okay if it improves alignment of equals signs or arrows (<-).

```R
plot(x    = x.coord,
     y    = data.mat[, MakeColName(metric, ptiles[1], "roiOpt")],
     ylim = ylim,
     xlab = "dates",
     ylab = metric,
     main = (paste(metric, " for 3 samples ", sep = "")))
```

Do not place spaces around code in parentheses or square brackets. 
Exception: Always place a space after a comma.

GOOD
```R
if (debug)
x[1, ]
```
BAD
```R
if ( debug )  # No spaces around debug
x[1,]  # Needs a space after the comma 
```

# Curly braces

An opening curly brace should never go on its own line; a closing curly brace should always go on its own line

```R
if (is.null(ylim)) {
  ylim <- c(0, 0.06)
}
```

# Surround else by braces

An else statement should always be surrounded on the same line by curly braces.

```R
if (condition) {
  one or more lines
} else {
  one or more lines
}
```

# Assignment

Use `<-`, not `=`, for assignment.

**GOOD**: 
`x <- 5`

BAD: 
`x = 5`

# General layout and ordering

1. Copyright statement comment
2. Author comment
3. File description comment, including purpose of program, inputs, and outputs
4. `source()` and `library()` statements
5. Function definitions

# Comments

Comment your code. Entire commented lines should begin with # and one space.

Short comments can be placed after code preceded by two spaces, #, and then one space.

```R
# Create histogram of frequency of campaigns by pct budget spent.
hist(df$pct.spent,
     breaks = "scott",  # method for choosing number of buckets
     main   = "Histogram: fraction budget spent by campaignid",
     xlab   = "Fraction of budget spent",
     ylab   = "Frequency (count of campaignids)")
```

# Function Definitions and Calls

Function definitions should first list arguments without default values, followed by those with default values.

In both function definitions and function calls, multiple arguments per line are allowed; line breaks are only allowed between assignments. 

# Function documents

Follow `roxygen2` format

```R
#' Illustration of crayon colors
#'
#' Creates a plot of the crayon colors in \code{\link{brocolors}}
#'
#' @param method2order method to order colors (\code{"hsv"} or \code{"cluster"})
#' @param cex character expansion for the text
#' @param mar margin parameters; vector of length 4 (see \code{\link[graphics]{par}})
#'
#' @return None
#'
#' @examples
#' plot_crayons()
#'
#' @export
plot_crayons <-
function(method2order=c("hsv", "cluster"), cex=0.6, mar=rep(0.1, 4))
{ ... }
```