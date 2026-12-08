# dt-ht-looker-template
Template repository for Looker use case projects on the Pluto platform. Every new use case dashboard gets its own repository created from this template.
dt-ht-looker-template

Repository structure
manifest.lkml            Project settings and constants
models/                  One model per use case
views/
  sources/               One view per consumption layer table or view, no business logic
  semantic/              Business logic: measures, derived fields (refinements of source views)
metadata/                Labels, descriptions, groups (refinements of source views)
explores/                Explores used by the model
dashboards/              LookML dashboards
scripts/promote.py       Deploys a LookML project's production branch through the Looker API
.gitlab-ci.yml           Promotion jobs for TEST and PROD
Source, semantic and metadata layers are kept apart with LookML refinements
(view: +name { ... }). The model includes them in this order, so later layers
add to earlier ones: sources -> semantic -> metadata.
Naming rules (proposal, to confirm)
   Object    Rule    Example    Repositorydt-ht-looker-<use_case>dt-ht-looker-pilotModel file<use_case>.model.lkmlpilot.model.lkmlSource viewname of the BigQuery table or viewdlq_messages.view.lkmlSemantic / metadata file<view>_semantic, <view>_metadatadlq_messages_semantic.view.lkmlExplore file<explore>.explore.lkmldlq_messages.explore.lkmlDashboard<use_case>_<topic>.dashboard.lookmlpilot_overview.dashboard.lookml  
All names in snake_case, English.
Environments and branches
   Branch    Looker project    Connection    feature / personal branchLooker development modeTESTtestTEST LookML project (production branch test)TESTmainPROD LookML project (production branch main)PROD  
test and main are protected: changes only through merge requests;
merges into main need approval.
Development flow

Turn on development mode in the TEST LookML project.
Make the change, run Validate LookML, commit to your personal branch.
Open a merge request into test; after review, merge.
The CI job deploys the TEST LookML project. Check the change in TEST.
Open a merge request from test into main; after approval, merge.
The CI job deploys the PROD LookML project.

New use case repository from this template

Create the repository from the template (GitLab: New project -> Create from template -> Group).
Rename models/example.model.lkml and set the connection.
Replace the example views, explore and constants in manifest.lkml.
Create the TEST and PROD LookML projects in Looker and connect them to the repository.
Ask the Looker administrator to configure the model (allowed connection)
and add it to the model sets of the roles that need it.
Set the CI/CD variables listed in .gitlab-ci.yml.

CI/CD variables (masked, protected)
   Variable    Meaning    LOOKERSDK_BASE_URLLooker API URL, e.g. https://.looker.comLOOKERSDK_CLIENT_IDAPI client ID of the deploy userLOOKERSDK_CLIENT_SECRETAPI client secret of the deploy userLOOKER_PROJECT_TESTName of the TEST LookML projectLOOKER_PROJECT_PRODName of the PROD LookML project  
Never commit credentials to the repository.
