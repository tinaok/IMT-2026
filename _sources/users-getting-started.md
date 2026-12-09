# Registration (the first thing we do)

The hands-on sessions run in the cloud, on [Pangeo@EOSC](https://pangeo-data.github.io/pangeo-eosc/). **We do the steps below together at the very start of the course.** They are free and take about 15 minutes. The lecturer approves your request during the first break, and we use Pangeo@EOSC from 11:00.

## What are you registering for?

This morning's supercomputers (HPC) are one machine in one centre: you ask that centre for an account. The cloud we use today is the other way of sharing computers: many centres in many countries, joined in a federation.

- **EGI** is the European federation of research computing centres. It grew out of the computing *grid* built to process the data of CERN's Large Hadron Collider. **EGI Check-in** is its single login: one identity (here, your ORCID) for all the centres.
- **EOSC**, the European Open Science Cloud, is the European Union's umbrella for research data and services. EGI provides computing resources to it.
- A **Virtual Organisation** (VO) is a group of users who share resources in the federation. Ours is `vo.pangeo.eu`.
- **Pangeo@EOSC** is a JupyterHub with Dask, run by the Pangeo community on cloud resources provided through EGI. See {doc}`pangeo`.

::::{grid} 1 1 3 3
:gutter: 3

:::{grid-item-card} 1. EGI Check-in account
:link: step1-egi
:link-type: ref

Sign in with ORCID (create one first if needed).
:::

:::{grid-item-card} 2. Join `vo.pangeo.eu`
:link: step2-vo
:link-type: ref

Paste one sentence in the reason field. The lecturer approves it during the first break.
:::

:::{grid-item-card} 3. Copernicus Marine account
:link: step3-cmems
:link-type: ref

Needed to read the GLORYS ocean model. Check that you can log in.
:::
::::

(step1-egi)=
## Step 1: create an EGI Check-in account

Pangeo@EOSC uses [EGI Check-in](https://www.egi.eu/service/check-in/) for login.

1. If you do not have an [ORCID iD](https://orcid.org/), [register at ORCID](https://orcid.org/register) first (a few minutes).
2. Follow the [EGI Check-in sign-up instructions](https://docs.egi.eu/users/aai/check-in/signup/). We recommend choosing **ORCID** as your login method.

(step2-vo)=
## Step 2: request membership of `vo.pangeo.eu`

You must be a member of the Virtual Organisation `vo.pangeo.eu`.

1. Signed in with the account from step 1, open the [enrolment URL](https://aai.egi.eu/auth/realms/id/account/#/enroll?groupPath=/vo.pangeo.eu).
2. In the **"reason to join"** field, paste exactly this sentence:

   ```text
   Attend the IMT Atlantique course on distributed computing, December 2026
   ```

3. Check and click `Submit`.

:::{warning}
Requests are approved **by hand** by the lecturer. You cannot log in to Pangeo@EOSC until you are approved, so submit your request before the first break. EGI sends you an email when you are approved.
:::

(step3-cmems)=
## Step 3: create a free Copernicus Marine account

The notebook downloads ocean model data (GLORYS global ocean physics reanalysis) from the [Copernicus Marine Service](https://data.marine.copernicus.eu/).

1. Register at [https://data.marine.copernicus.eu/register](https://data.marine.copernicus.eu/register) (an email address is enough; click the link in the confirmation email).
2. Keep your **username** and **password**.
3. Log in once at [https://data.marine.copernicus.eu/](https://data.marine.copernicus.eu/) to check that they work.

In the first notebook you will be asked once for the username and password (`copernicusmarine.login()`). They are stored in `~/.copernicusmarine/.copernicusmarine-credentials` in your persistent home directory on Pangeo@EOSC.

## In the afternoon: accounts for Cubes and Clouds

Not now: we create these together in the afternoon, for the last part of the day ({doc}`cubes-and-clouds`, a free MOOC with a certificate). They are free accounts on:

- [EO College](https://eo-college.org/courses/cubes-and-clouds/)
- the [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu)

## Done

Once approved (EGI sends you an email), use the launch link of {doc}`pangeo-eosc`. If something fails, open an [issue](https://github.com/tinaok/IMT-2026/issues) or tell the lecturer.

The general Pangeo@EOSC guide is [here](https://pangeo-data.github.io/pangeo-eosc/users/users-getting-started.html).
