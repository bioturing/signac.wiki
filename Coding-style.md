Welcome to the Signac Coding-style!

# File name
* Must be meaningful
* Ends with .R

**GOOD**: predict_ad_revenue.R <br>
BAD: foo.R

# Identifiers
* All lower case letters and words separated with dots (**variable.name**)
* Function names have initial capital letters and no dots (**FunctionName**) <br>
_Exception_: When creating a classed object, the function name (_constructor_) and class should match (e.g., _lm_).

# Line length
The maximum line length is 80 characters.

# Indentation
Tab: 4 spaces

 <p>
            Place spaces around all binary operators (<code>=</code>,
            <code>+</code>, <code>-</code>, <code>&lt;-</code>, etc.).
            <br/><em> Exception:  Spaces around <code>=</code>'s are
            optional when passing parameters in a function call.</em>
          </p>
          <p>
            Do not place a space before a comma, but always place one after a
            comma.
            <br/><br/> GOOD:
          </p>
<pre>tab.prior &lt;- table(df[df$days.from.opt &lt; 0, "campaign.id"])
total &lt;- sum(x[, 1])
total &lt;- sum(x[1, ])</pre>
          <p>
            BAD:
          </p>
<pre><span style="color:red">tab.prior &lt;- table(df[df$days.from.opt&lt;0, "campaign.id"])  # Needs spaces around '&lt;'
tab.prior &lt;- table(df[df$days.from.opt &lt; 0,"campaign.id"])  # Needs a space after the comma
tab.prior&lt;- table(df[df$days.from.opt &lt; 0, "campaign.id"])  # Needs a space before &lt;-
tab.prior&lt;-table(df[df$days.from.opt &lt; 0, "campaign.id"])  # Needs spaces around &lt;-
total &lt;- sum(x[,1])  # Needs a space after the comma
total &lt;- sum(x[ ,1])  # Needs a space after the comma, not before</span>
</pre>
          <p>
            Place a space before left parenthesis, except in a function call.
          </p>
          <p>
            GOOD:
            <br/><code>if (debug)</code>
          </p>
          <p>
            BAD:
            <br/><code><span style="color:red">if(debug)</span></code>
          </p>
          <p>
            Extra spacing (i.e., more than one space in a row) is okay if it
            improves alignment of equals signs or arrows (<code>&lt;-</code>).
          </p>
<pre>plot(x    = x.coord,
     y    = data.mat[, MakeColName(metric, ptiles[1], "roiOpt")],
     ylim = ylim,
     xlab = "dates",
     ylab = metric,
     main = (paste(metric, " for 3 samples ", sep = "")))
</pre>
          <p>
            Do not place spaces around code in parentheses or square brackets.
            <br/><em> Exception:  Always place a space after a comma.</em>
          </p>