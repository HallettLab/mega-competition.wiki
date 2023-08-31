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
 