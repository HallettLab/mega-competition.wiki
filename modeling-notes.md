# Modeling Notes to go along with diagnostic plots. Put the newest entry at the top of the page.

# Model Versions 12/04/2023 & 12/06/2023
##** BRHO: **correlations b/w epsilons are much better; still a bit of weird correlation b/w epsilons and lambdas, but points are a little more spread out
* Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda. 
* Lambda priors: exp(0.001) 
* Lambda: bounded between 0-10,000
* Sigma: sigma ~ gamma(1, 1);
* epsilon ~ gamma(sigma, sigma)
* Alphas: unbounded
* Alpha priors: normal(0,5) uninformative
* Fecundity ~ neg_binomial_2(F_hat)
* Adapt_delta: 0.9
* Max_treedepth: 10
* Thin: 2
* Iterations: 3000
## **GITR** fit with no warnings; correlations b/w epsilons are much better; still a bit of weird correlation b/w epsilons and lambdas, but points are a little more spread out
* Model inputs, same as BRHO
## **ACAM **
* Lambda priors differed from BRHO & GITR models: exp(0.009)

# Model Version 11/27/2023
## Species 
GITR
### Model description
Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda. Precip base and deviation terms are included in the exponent, i.e. exp((lambda_base + lambda_dev*trt[i]) - alphas)
### Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.99  
Max_treedepth: 15 
Thin: 2
Iterations: 10000
### Outputs & Diagnostics
Rhat vals: 
n_eff:
Traceplots: 
* Epsilon, sigma: 
* Lambda_base, lambda_dev:
* All alphas and alpha_devs: 
Pairs plots:
* epsilons
* lambda_dev
* alphas 


## Species 
MICA
### Model description
Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda. Precip base and deviation terms are included in the exponent, i.e. exp((lambda_base + lambda_dev*trt[i]) - alphas)
### Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.99  
Max_treedepth: 15 
Thin: 2
Iterations: 15000
### Outputs & Diagnostics
Rhat vals: 
n_eff:
Traceplots: 
* Epsilon, sigma: 
* Lambda_base, lambda_dev:
* All alphas and alpha_devs: 
Pairs plots:
* epsilons
* lambda_dev
* alphas 

## Species 
PLER
### Model description
Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda. Precip base and deviation terms are included in the exponent, i.e. exp((lambda_base + lambda_dev*trt[i]) - alphas)
### Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.99  
Max_treedepth: 15 
Thin: 2
Iterations: 15000
### Outputs & Diagnostics
Rhat vals: all over the place from 1.08 to 280 something 
n_eff: 2 or 3 for almost everything except a few epsilon values
Traceplots: 
* Epsilon, sigma: one chain didn't mix well, pretty much just a straight line (so maybe not exploring parameter space?).
* Lambda_base, lambda_dev: lambda_base - one chain did NOT mix well at all, much higher; lambda dev mixed well
* All alphas and alpha_devs: One chain consistently far off from the other 2
Pairs plots:
* epsilons - very correlated with each other; 
* lambda_dev - somewhat correlated with epsilons; lambda_base - just looks weird probably reflecting how one chain didn't mix.
* alphas - look very weird, again reflecting unmixed chain probably


# Model Version 11/08/2023
## Model description
Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda. Precip base and deviation terms are included in the exponent, i.e. exp((lambda_base + lambda_dev*trt[i]) - alphas)

## Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.99  ## adjusted this up as there was still 1 divergent transition in the 11/01 model
Max_treedepth: 15 ## adjusted this up as there were 1697 transitions that exceeded the max treedepth
Thin: 2
Iterations: 15000

## didn't run: 
Chain 1:   Stan can't start sampling from this initial value.
Chain 1: Rejecting initial value:
Chain 1:   Log probability evaluates to log(0), i.e. negative infinity.

# Model Version 11/08/2023 take 2
## Model description
Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda. Precip base and deviation terms are NOT included in the exponent as this ran into some issue and couldn't sample
stopped running this to run the take 3 version instead

## Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.99  ## adjusted this up as there was still 1 divergent transition in the 11/01 model
Max_treedepth: 15 ## adjusted this up as there were 1697 transitions that exceeded the max treedepth
Thin: 2
Iterations: 15000

## Outputs & Diagnostics
All Rhat vals = 
n_eff: 

Traceplots: 
* Epsilon, sigma:
* Lambda_base, lambda_dev: 
* All alphas and alpha_devs: 

Pairs plots: 


# Model Version 11/08/2023 take 3
## Model description
Ricker model, with random effects, with NO precipitation deviation terms for alpha or lambda, just base terms

## Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95  
Max_treedepth: default
Thin: 2
Iterations: 6000

## Outputs & Diagnostics
All Rhat vals = 1
n_eff: in the 500's for epsilon values and in the 3000-4000's for lambda & alphas

Traceplots: 
* Epsilon, sigma: epsilons are slightly less 'fuzzy' than they should be - one chain mixed okay but not perfectly
* Lambda_base: not perfectly mixed, probably need more iterations 
* All alphas: well mixed 

Pairs plots: 
epsilon, sigma, lambda - all tightly correlated. 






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

# Model Versions Late Sept/Early Oct

Two different ways of specifying priors crashes the R session
#initials <- list(epsilon=rep(1,N), sigma = .01) ## initials from Bowler
  #initials1<-list(initials)
  ## Crashes R session

#list.init <- function(...)list(lambda_base = array(abs(as.numeric(rnorm(1,
   #                                                                   mean=log(mean(Fecundity))/N,
                                                                     # sd = abs(log(Fecundity)/N)
  #))),
  #dim = 1))
  ## crashes R session


# Model Version 10/12/2023
* Removed the two precip at once model structure
* Trying random effects in two different ways: transformed and untransformed
Non-Transformed
parameters{
real<lower=0> epsilon[N_blocks];
real<lower=0> sigma;
}
model{
sigma ~ gamma(0.001, 0.001);
epsilon ~ gamma(sigma, sigma)
}

Transformed
parameters{
real<lower=0> epsilon[N_blocks];
real sigma_0;
}
transformed_parameters{
real<lower=0> sigma;
sigma = exp(sigma_0);
}
model{
sigma_0 ~ normal(0, 1000);
epsilon ~ gamma(sigma, sigma)
}

I have been printing the epsilon values in both cases. The non-transformed scenario has really large negative numbers, like -711.923 or -526.261 that crop up and I am guessing cause the error that I have been experiencing. 

The transformed scenario has epsilon values that are mostly very close to 0 but still positive but some of these are 0's. This is probably what causes the errors for these models in this situation.

# Model version 10/18/2023
Trying to get the random effects to work still.

## Un-Transformed 
Model initials: 
initials <- list(lambda_base=100,
                 epsilon=1,
                 sigma= 1)
Model species: BRHO
Chains: 1
Parameters: 
* real<lower=0> epsilon[N_blocks];
* real<lower = 0> sigma;
* real<lower = 0, upper = 10000> lambda_base;
Transformed?: No 
Priors?: 
* sigma ~ gamma(0.001, 0.001);
* epsilon ~ gamma(sigma, sigma); // prior for group level random effects
* lambda_base ~ gamma(0.001, 0.001);
Problem epsilon values: nan
Other epsilon values: 2.85431e-56, 9.3087e-312, 2.90334e-307, 1, 9.33814e+252, 1.3252

Tried ACAM, AMME with everything else the same and got a similar error but no printed epsilon values

"Chain 1: Exception: lb_free: Lower bounded variable is -2.37197e-310, but must be greater than or equal to 0 (in 'string', line 38, column 2 to column 34)"

Tried PLER with everything the same and got printed epsilons and the same error
Epsilon values: 1, 1.52823e+160, 0, 3.34841e-307, 1.44638e-307
"Chain 1: Exception: lb_free: Lower bounded variable is -3.81903e-270, but must be greater than or equal to 0 (in 'string', line 38, column 2 to column 34)"

## Transformed
Model initials: 
initials <- list(lambda_base=100,
                 epsilon=1,
                 sigma= 1)
Model species: PLER
Chains: 1
Parameters: 
* real<lower=0> epsilon[N_blocks];
* real sigma_0;
* real<lower = 0, upper = 10000> lambda_base;
Transformed?: 
transformed parameters{
  real<lower = 0> sigma;
  sigma = exp(sigma_0);
}
Priors?: 
* sigma_0 ~ normal(0, 1000);
* epsilon ~ gamma(sigma, sigma); // prior for group level random effects
* lambda_base ~ gamma(0.001, 0.001);

Epsilon values: 1, 9.30957e-312, 0, 9.86901e-309, 1.95227e-312

BRHO, everything else the same. Epsilon values: 0.592365, 7.08682, 9.31017e-312, 1, 

# Model Version 10/26/23
Discovered the issue with adding random effects was that the block numbers were not sequential. Fixed this by creating a dummy variable for blocks that is sequential. The models now run for BRHO in one precip condition. 

Next steps: model both precip conditions together for alphas, then try adding lambdas if this works. 

I tried everything together yesterday and ran into divergent transitions and errors with the effective sample size, etc. 

I am also adjusting adapt_delta to 0.95 from the default of 0.8. This may help with divergent transitions. Also running the model for 8000 iterations rather than 6000 as some of the errors with ESS said they may be fixed by running the models with more iterations.

## Model description
Ricker model, with random effects, with precipitation deviation terms for alpha but NOT lambda.

## Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95
Max_treedepth: default
Thin: 2
Iterations: 8000

## Outputs & Diagnostics
All Rhat vals = 1
n_eff low for all epsilons, sigma, and lambda_base (I wonder if it's not fitting well due to the diff precip conditions?) - this is something that could be helped with more iterations?

Traceplots: 
* Epsilon, sigma, lambda_base: one chain was not well mixed 
* All alphas and alpha_devs were well mixed in all 3 chains

Pairs plots: 
* All epsilon values highly correlated
* Sigma not very correlated with epsilons

# Model Version 10/27/2023
## Model description
Ricker model, with random effects, with precipitation deviation terms for alpha but NOT lambda.

## Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95
Max_treedepth: default
Thin: 2
Iterations: 15000

## Outputs & Diagnostics
All Rhat vals = 1
n_eff better for epsilons, sigma, and lambda_base (now around 3000 some rather than like 87) - this is something that seems to have been helped by more iterations

Traceplots: 
* Epsilon, sigma, lambda_base: all 3 chains well mixed
* All alphas and alpha_devs: all 3 chains well mixed

Pairs plots: 
* All epsilon values highly correlated with each other still
* Sigma not very correlated with epsilons; also has a left-skewed distribution
* Lambda correlated with epsilons
* Alphas not correlated with each other or with lambda
* Alpha_base and alpha_dev for each species are correlated with each other; correlations range from -0.5665577 to -0.8751842
* Epsilon not correlated with alphas

# Model Version 11/01/2023
## Model description
Ricker model, with random effects, with precipitation deviation terms for alpha AND lambda.

## Model inputs
Lambda priors: gamma(0.001, 0.001) uninformative
Lambda: bounded between 0-10,000
Alphas: unbounded
Alpha priors: normal(0,5) uninformative
Fecundity ~ poisson(F_hat)
Adapt_delta: 0.95
Max_treedepth: default
Thin: 2
Iterations: 15000

## Outputs & Diagnostics
All Rhat vals = 1
n_eff: Lambda_dev 657, lowest, others are in 1000s or ~10000

Traceplots: 
* Epsilon, sigma: all well mixed
* Lambda_base, lambda_dev: lambda_base well mixed, lambda dev NOT, one chain is very thin
* All alphas and alpha_devs: all well mixed

Pairs plots: 
* strong correlation b/w epsilon 1-6 (drought blocks); strong correlation b/w lambda_base and epsilon 1-6 (makes sense as lambda_base is lambda in drought). Some correlation b/w lambda_dev and all epsilons, but not nearly as strong. 
* epsilon 7-11 very correlated with themselves.
* no correlation b/w lambdas and alphas; some moderate correlation b/w alpha_base and alpha_dev
* no correlation b/w alphas and epsilons/sigma


