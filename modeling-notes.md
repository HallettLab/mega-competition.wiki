# Model version 6/6/2023
## Model type
Ricker - due to finding many facilitative alpha parameters in both BH and Ricker models

## Data decisions 
Removed pairwise species combinations with less than 4 reps before modeling, will filter these alphas out after running the model

## Model inputs
Lambda priors: normal(max seed output in control in each treatment, sd of control seed output)
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,1)
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95
Max_treedepth: 20
Thin: 3
Iterations: 5000

# Model version 6/12/2023
## Model type
Ricker - due to finding many facilitative alpha parameters in both BH and Ricker models

## Data decisions 
Removed pairwise species combinations with less than 4 reps before modeling, will filter these alphas out after running the model
Constrained lambda priors by dividing the sd of each distrib by 50. This is an attempt to get the lambdas to align better with the raw data (i.e. is seed production greater in Control or Drought?). 

## Model inputs
Lambda priors: normal(mean seed output in control in each treatment, sd of control seed output/50)
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,1)
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95
Max_treedepth: 20
Thin: 3
Iterations: 5000

## Constraining problem models
Constrained lambda priors of AMME_C, BRNI_C, BRNI_D, and MAEL_D models by sd/50
Constrained lambda priors of ACAM_D model by sd/16

## Posterior file path
Models/CW/ricker_model/posteriors/lambda_prior_mean/seeds_",i,"_",j,"_posteriors_Ricker_meanLpriors_constrainedby_", k, ".rdata
Where i = species, j = treatment, and k = the amount the sd was divided by for models that were constrained (50)

# Model Version - 8/15/23 (IP)
## Notes
* Constraining the priors was not efficiently correcting issues with the pairs plots- had to constrain so much that it seemed highly unrealistic.
* Could try new lambda prior distribution - negative binomial rather than poisson as this should fit the seed production data better - suggestion from Malyon Bimler - should have some code to follow soon.
* Earlier threads to pick back up on from June: 
* * Modeling exercise: what are the combined effects of precip and competition on lambda? Try a formulation of the Ricker model that includes a beta term for a water effect and an alpha for all the weed species combined and then run with just the control plot (no planted background) data in both precip conditions
* * Test out models with intraspecific facilitation that include a squared term to reduce lambda at a certain density

# Model Version - 8/18/23 (Modeling exercise with precip term, beta)
## Model type: Ricker, modified with new precip term beta

## Model Inputs
Lambda priors: normal(mean seed output in control in each treatment, sd of control seed output/50)
Lambda: bounded between 0-10,000
Alpha_weeds: unbounded
Alpha priors: normal(0,1)
Beta: bounded by -0.999
Beta priors: normal(0,1); also tried normal (1,1)
p: precipitation term - 0 or 1
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95
Max_treedepth: 20
Thin: 3
Iterations: 5000

## Notes
Models ran fine, beta was centered on 0 in all cases. Might be an artifact of modeling precipitation as a binary term?
Might need to find a way of modeling precipitation differently?

# Model Version - 8/29/2023
Attempting to incorporate random effects and run the model as a negative binomial distribution rather than a poisson. Although I feel that the code is mostly right, it is crashing R to run just one species and precip condition. I will start by incorporating random effects into the poisson model and get this to work. I am considering also lumping all weeds together so that there is one term not 6.

Actually, it seems like this is a known issue in running multi-level models in rstan and might have to do with the version of StanHeaders that is used. Specifically, an older version of StanHeaders might work while the newer one doesn't, allegedly.

# Model Version - 8/31/2023
## Model type: 
Ricker with fecundity modeled as a negative binomial rather than a poisson distribution. 
## Notes: 
Using the negative binomial model meant adding a term, phi, to account for the overdispersion of the negative binomial distribution
The models ran, which is a change from trying to run the hierarchical models including random effects. However, the output posterior file is really small (65B) and does not load any data in. So something is going wrong still...

# Model Version - 9/1/2023
## Model Type: 
Ricker modeled as poisson distribution; code & model recommendations from Lauren Shoemaker

## Changes
* Change lambda priors to non-informative; it is NOT okay to use the data you are modeling as your priors (i.e. using mean seed output as the lambda prior); this is double-dipping.
* Changed data input for interactions - rather than seeds in of background species (a back-calculated value) we use just the stem counts to keep it simpler and not rely on transformations.
* Modeling both precip conditions together now- data include a treatment column (0 = dry, 1 = wet); the model includes two terms for each parameter influenced by precip, i.e. lambda_base (when dry) and lambda_dev (the amount lambda changes in wet conditions). All the alphas have this as well. Will need to do simple math with the posteriors to get lambda wet (i.e. for each obs drawn from the posterior, lambda dry + lambda_dev = lambda wet).
* Also added in random effects of block, but did this multiplicatively rather than additively, based on Lauren's advice.
 
## Notes 
* this is still not running, keep getting the errors 'Rejecting initial value:', 'Error evaluating the log probability at the initial value' and then 'Exception: poisson_lpmf: Rate parameter[1] is -____ but must be non-negative'; the location of this error in the code shows as the line of the biological model with alpha_taca. This is not a bounded variable... so I'm a bit confused why this is showing up.
* Tried removing the lambda_base and lambda_dev and leaving it just as lambda as Lauren thought this could potentially be a problem since lambda is bounded to be a positive value; this didn't do anything

# Model Version 9/5/2023
Same model as 9/1, tweaking to get rid of the 'Rejecting initial value' errors

## Tweaks: 
* Adding a lower bound to epsilon in the model parameter section and removed the sigma lower bound (based on code from Bowler et al. 2022). Did change where the error was at and slightly changed the error itself 'Exception: lb_free: Lower bounded variable is -______. but must be greater than or equal to 0'
* Tried removing bounds for both epsilon and sigma - definitely not this, ran into an error 'Exception: gamma_lpdf: Shape parameter is -____, but must be positive finite'; seems like sigma definitely needs the lower bound

# Model Version: 9/13/2023
Still trying to get models from Lauren Shoemaker to run. Using only BRHO currently for simplicity. Removed random effects, treatment effects (i.e. lambda_base and lambda_dev), changed priors back to informative (normal distrib rather than gamma). None of these solved the issue. Finally, taking out the germination term and replacing with a constant fixed it... not sure why this was kicking up an issue, but will continue to look into and add pieces of the model back in to see if it keeps working.

## uninformative lambda prior - added this in and model still ran

## adding in random effect of block - back to the previous errors...
Chain 1: Rejecting initial value:
Chain 1:   Error evaluating the log probability at the initial value.
Chain 1: Exception: poisson_lpmf: Rate parameter[267] is -3.71966e-310, but must be nonnegative! (in 'string', line 164, column 2 to column 30)
Chain 1: 
Chain 1: Initialization between (-2, 2) failed after 100 attempts. 
Chain 1:  Try specifying initial values, reducing ranges of constrained values, or reparameterizing the model.
[1] "Error : Initialization failed."
[1] "error occurred during calling the sampler; sampling not done"

## remove random effects & try modeling treatments together
This ran including ONLY lambda_base and lambda_dev
Trying with the dev terms for all alphas - this is running too
Tried with 4 chains and this ran

## add germination parameter back in
didn't run again
the germination vector is 1s and 0s so this might be why it is not running. Doesn't seem right here...
Ohh... I use g_i <- as.integer(dat$mean.germ) to create germination data and this apparently turns decimals b/w 1 and 0 to 0. 
This model runs when data input is changed to g_i <- dat$mean.germ

# Model Version 9/14/2023
Try out models with the precipitation deviation term for all species with 4 chains each. Then check the diagnostics for these models. 
Got this to work for BRHO and ANAR. Tried ACAM but took too long. Have avoided doing all species for this reason. 
For some reason alpha_lomu_dev parameter is not showing up in the posterior distribution