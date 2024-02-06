MixME uses standard age-structured equations to model the dynamics of fleets and stocks. These equations describe the mortality and harvesting processes for each age-class in continuous-time within a single time-step - usually taken to be a single year - and yield the catches (in terms of landings and discard numbers) for each fleet in that time-step and the survivors at the beginning of the next time-step. Recruitment occurs at be beginning of each time-step according to a parametric stock-recruitment relationship.

The important implication is that changes in parameter values, such as natural mortality or catchability, can only occur between time-steps.

# Population dynamics

For a stock $s = 1,\dots,n^s$ of age group $a = 1,\dots,A$, where $A$ is a plus-group of the oldest age-groups, the number of individuals $N$ in each age group at the beginning of year $y$ is:

$$
\begin{align}
N_{s,1,y} &= R_{s,y} \\
N_{s,a,y} &= N_{s,a-1,y-1}\exp^{-(M_{s,a-1,y-1}+F_{s,a-1,y-1})}\text{, where } 1 < a < A \\
N_{s,A,y} &= N_{s,A-1,y-1}\exp^{-(M_{s,A-1,y-1}+F_{s,A-1,y-1})} + N_{s,A,y-1}\exp^{-(M_{s,A,y-1}+F_{s,A,y-1})}
\end{align}
$$

where $R$ is the number of recruits predicted from a stock-recruitment relationship, $F$ is the instantaneous rate of fishing mortality and $M$ is the instantaneous rate of natural mortality.

# Harvesting

The overall rate of fishing mortality for each age group of a given population is the sum of the fleet-specific partial fishing mortalities,

$$F_{s,a,y} = \sum_f{F_{f,s,a,y}}$$

where fleet $f = 1,\dots,n^f$. The fleet-specific partial selection pattern for each stock is:

$$Sel_{f,s,a,y} = \frac{F_{f,s,a,y}}{\sum_a{F_{f,s,a,y}}}$$

This allows for easy calculation of overall species selection patterns. The fleet-specific partial fishing mortality is:

$$F_{f,s,a,y} = Sel_{f,s,a,y} \cdot q_{f,s,y} \cdot E_{f,y}$$

where $q$ is the fleet- and stock-specific catchability, and $E$ is the fleet effort. The catch $C$ for each fleet is given by the Baranov catch equation:

$$C_{f,s,a,y} = \frac{F_{f,s,a,y}}{F_{s,a,y} + M_{s,a,y}} \cdot N_{s,a,y}\left(1-\exp^{-(F_{s,a,y}+M_{s,a,y})}\right)$$

# Fishing fleet dynamics

Fleet-specific effort is constrained by the availability of quota.