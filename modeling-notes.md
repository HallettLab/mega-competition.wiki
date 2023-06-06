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

## Constraining problem models
Constrained lambda priors of AMME_C, BRNI_C, BRNI_D, and MAEL_D models by sd/50
Constrained lambda priors of ACAM_D model by sd/16

## Posterior file path
Models/CW/ricker_model/posteriors/lambda_prior_max/seeds_",i,"_",j,"_posteriors_Ricker_maxLpriors_constrainedby_", k, ".rdata
Where i = species, j = treatment, and k = the amount the sd was divided by for models that were constrained (16, 50, or none)