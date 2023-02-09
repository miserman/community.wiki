Projects in the community package are sets of files and directories defined by specification files, such as [inst/specs/site.json](../blob/main/inst/specs/site.json).

Each project type has an initialization function (e.g., [init_site()](../blob/main/R/init_site.R)), which writes the project's template (the base directories and files, some of which have placeholder content).

The goal of these project definitions is to reduce the amount of specification required by the user with each function call -- they explicitly make and verify assumption about file locations.

### Checking

The [check_template()](../blob/main/R/check_template.R) function checks the provided directory against the given project's spec. Part of this check is for existence of the directories and files listed in the spec. If this check fails, the project is considered invalid (i.e., it is assumed the given directory is not a project directory). Another, looser check is for placeholder content, which can be used to prompt project creators to replace the placeholder content.

`check_template` is called from project-dependent functions, to see if they are actually pointing to an appropriate project directory. For instance, [datacommons_refresh()](../blob/main/R/datacommons_refresh.R) depends on the `datacommons` project type, so it calls `check_template("datacommons", dir = dir)`, and aborts if the check fails.

### Project Sensitivity

Template checks are also used to change the behavior of less dependent functions. For instance, [data_add()](../blob/main/R/data_add.R) only requires a `datapackage.json` file (as created by [init_data()](../blob/main/R/init_data.R)), which is specified by its `package_path` argument. `data_add` can also be called from within a `site` project, in which case, the package is expected to be in a `docs/data` subdirectory of the `site`'s root directory, so `data_add` calls `check_template("site", dir = dir)`, and changes its `dir` argument accordingly if it is in a `site` project.