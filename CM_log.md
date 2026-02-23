# Log file for CM's attempt at simulation study

Rate your expereince:

|          | Competency|
|----------|-----------|
| Python   | Competent |
| R        | Expert    |
| Git      | Expert    |
| DES      | Competent |
| NHS Data | Expert    |
| Statistical Modelling  | Expert |


# Study steps

## 1. Model Understanding.
a. Yes, I was able to understand what the model is simulating: a discrete event simulation of a stroke care pathway across acute and community services.
b. The model objectives were to estimate the probability that patients cannot be immediately admitted to acute, community rehab unit or ESD: the probability of delay (expressed as the reciprocal).  Several scenarios were tested, and distributions fitted to source data.  Parameters file feeds distributions and their parameters into the model, which are presumably calculated from your local data if applying to your own.

## 2. Model replication
As a point of process, I cloned the repository first, then created a Markdown file to record my answers.  This is out of sequence with the instructions.
I then built a virtual environment from the requirements.txt, but had to google to remind myself of exact syntax.
Instructions say to use conda, but I'd automatically set up using venv.  I was under the impression that the conda licensing change a few years ago prevented NHS use without a paid license.  Went back and used conda instead, as it didn't update the python version when using venv.
Took ages, as conda isn't visible in default terminals and restrictions on machine mean I can't change defaults.  When activating the conda env, it was activating base env instead of pydesrap_stroke, but I couldn't easily see it.  Suggest updating activation instructions to: `conda activate pydesrap_stroke`
Using Positron (Posit's VSCode-based IDE for R/Python and other data science languages.)

a. Yes, I was able to run the initial test without changing parameter configs.  I was also able to run with small changes to config via edits to two distributions in parameters (see cc_test_run.ipynb).

b. As described above, main issue is environments with Python (and less so with R).  Once that was resolved, I was able to execute.  There was an issue with incorrect f string syntax on one of the functions, which I can only assume was a Python version issue that persisted.  I think that the data input requirements are quite unclear, and take someone with strong enough background in modelling to see what it appears to be distribution parameters that were calculated from source data, rather than the data itself.  For NHS reuse, you can't assume that that many people in the workforce (despite technical jobs) have much technical training.  Data dictionary file is a step towards this, but is not practically useful, as it's a bit step to transform/prepare source data the same before calculating metrics.

## 3. Reflection
a. The model could be quite useful in our context, if our stroke  pathways and processes are approximately the same.  Even if not, it's a good template to adjust to different pathways and populate, using the structures in the repositories.
Scenarios we'd be keen to explore with such a model would be things like:
* Varying capacity of stroke unit and rehab etc. and visualising flow and bottleneck
* Varying time in stroke unit and rehab
* Altering the balance of admission for different severities of stroke, and associated time requirements in stroke unit and rehab
* Running the model forward over years with growth / capacity assumptions from our wider population modelling remit in the ICB.
* Examining % patients recieving care to any relevant standards (e.g. time in rehab) and how this varies under pressure.


## 4. Re-parametrisation
This is not as easy as 'what you have access to' as you don't routinely have access to everything you need. This might be easier within a trust where all services are provided and record level data could be shared.  For and ICB or other organisation, or data split across orgs (e.g. acute data from acute Trust A, and rehab from Community Trust B), data sharing agreements would be required, pseudonymisation via DSCRO etc.  Depending on IG context (service redesign, or research) different requirements around ethics approval may be needed as implied consent is not appropriate in most contexts.

a.  This would likely be from trust data alone, but possibly available in SUS/CDS, or national stroke audit datasets.  One of the key things that is missing is a data definition/extraction ruleset.  This is particularly important so we are not comparing 'apples' with 'pears'.  This would be including things like exclusions applied, how data are joined, any transformations / aggregations and grouping factors.  This is commonly done in SQL, and should probably include the SQL.  That's always my preference in a repository for a project like this.
Data required:
* Acute trust stroke admission data including: Diagnoses / acuity from acute,  Date / time of admissions and discharges (los and arrival rate from this), and whether patients were on acute stroke ward.
* For rehab, admissions to rehab unit, length of stay on unit
* For both settings, capacity data.
* Population-based forecast/simulation of future demand requirement.

b. To fit the data, after sourcing the required elements (e.g. inter-arrival times, LOS etc.):
* histogram all distributions and visually inspect for skew, kurtosis (although I don't think anything is normally distributed here), and particularly for outliers.
* investigate all outlier groups etc. to understand mechanism / why before proceeding.
* Fit distributions and parameter estimates with something like `fitdistrplus` in `R` (https://lbbe-software.github.io/fitdistrplus/)
* Harvest parameters (and potentially any changes to distribution assumptions) and update the `parameters.json`.

c. There is no way this is possible from ICB within 4 hours.  It would take that long to have conversations to get the data provided, and longer to get extracted and shared.  I appreciate the good will of the study here but, unless you are already sitting on the data, you can't do that in the time constraint.

## 5. Reuse

a. Don't know yet.  Would require building a stakeholder group and mapping the local context first.  Experience has taught us that colleagues who are immersed in the service often launch into detail, and we have to ride a line where we simplify and lean on 'all models are wrong but some are useful'.  We'd usually start with something like a simple pathway model, or a Causal Loop diagram if doing something in public health or with system dynamics. Suspect that would take longer than updating the model to be honest.

b. Not able to do this.

c. Not able to do this.
