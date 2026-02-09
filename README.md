# vectorcast_bitbucket_pipelines

Integration between VectorCAST and BitBucket Pipeline

# Installation

This repository uses a git submodule so make sure when you clone this repository, clone with _--recurse-submodules_ option
       
# Summary

This integration allows the user to execute
[VectorCAST](http://vector.com/vectorcast) Projects in BitBucket Pipelines

Results can be published in the following formats
* Coverage results to 
    **_Bitbucket Pipeline_** - Sends data back to job as a Metrics report
    **_SonarQube_**: **_Cobertura_** (xml_data/cobertura)
* Test Results
    * To **_Bitbucket Action_**: **_JUnit_** (xml_data/junit)
    * To **_SonarQube_**: **_CppUnit_** (xml_data/sonarqube) 

A YAML CI files are provided:

- bitbucket-pipelines.yml - Parallel/Serial build-execute of a VectorCAST Project with options of result output format 

# Calling Action

The python scrip `vcast_exec.py` is the main driver for build/execute VectorCAST Projects.  You can run environments in parallel by specifying `--jobs #`

The API for vcast_exec.py follows:

```
    usage: vcast_exec.py [-h] [--build-execute] [--build | --incremental]
                         [--output_dir OUTPUT_DIR] [--source_root SOURCE_ROOT]
                         [--html_base_dir HTML_BASE_DIR] [--cobertura]
                         [--cobertura_extended] [--lcov] [--junit] [--export_rgw]
                         [--sonarqube] [--pclp_input PCLP_INPUT]
                         [--pclp_output_html PCLP_OUTPUT_HTML]
                         [--exit_with_failed_count [EXIT_WITH_FAILED_COUNT]]
                         [--check_build_log] [--aggregate] [--metrics]
                         [--fullstatus] [--utfull] [--tcmr] [--noindex]
                         [--jobs JOBS] [--ci] [-l LEVEL] [-e ENVIRONMENT]
                         [--gitlab | --azure] [--print_exc] [--timing] [-v]
                         [--version]
                         [ManageProject]

    positional arguments:
      ManageProject         VectorCAST Project Name

    optional arguments:
      -h, --help            show this help message and exit

    Script Actions:
      Options for the main tasks

      --build-execute       Builds and exeuctes the VectorCAST Project
      --build               Only builds the VectorCAST Project
      --incremental         Use Change Based Testing (Cannot be used with --build)

    Metrics Options:
      Options generating metrics

      --output_dir OUTPUT_DIR
                            Set the base directory of the xml_data directory.
                            Default is the workspace directory
      --source_root SOURCE_ROOT
                            Set the absolute path for the source file in coverage
                            reporting
      --html_base_dir HTML_BASE_DIR
                            Set the base directory of the html_reports directory.
                            The default is the workspace directory
      --cobertura           Generate coverage results in Cobertura xml format
      --cobertura_extended  Generate coverage results in extended Cobertura xml
                            format
      --lcov                Generate coverage results in an LCOV format
      --junit               Generate test results in Junit xml format
      --export_rgw          Export RGW data
      --sonarqube           Generate test results in SonarQube Generic test
                            execution report format (CppUnit)
      --pclp_input PCLP_INPUT
                            Generate static analysis results from PC-lint Plus XML
                            file to generic static analysis format (codequality)
      --pclp_output_html PCLP_OUTPUT_HTML
                            Generate static analysis results from PC-lint Plus XML
                            file to an HTML output
      --exit_with_failed_count [EXIT_WITH_FAILED_COUNT]
                            Returns failed test case count as script exit. Set a
                            value to indicate a percentage above which the job
                            will be marked as failed
      --check_build_log     Checks build log for a list of error phrases. Returns
                            failure if any are found.

    Report Selection:
      VectorCAST Manage reports that can be generated

      --aggregate           Generate aggregate coverage report VectorCAST Project
      --metrics             Generate metrics reports for VectorCAST Project
      --fullstatus          Generate full status reports for VectorCAST Project
      --utfull              Generate Full Reports for each VectorCAST environment
                            in project
      --tcmr                Generate Test Cases Management Reports for each
                            VectorCAST environment in project
      --noindex             Stops index.html report that ties all the other HTML
                            reports together from being created

    Build/Execution Options:
      Options that effect build/execute operation

      --jobs JOBS           Number of concurrent jobs (default = 1)
      --ci                  Use Continuous Integration Licenses
      -l LEVEL, --level LEVEL
                            Environment Name if only doing single environment.
                            Should be in the form of compiler/testsuite
      -e ENVIRONMENT, --environment ENVIRONMENT
                            Environment Name if only doing single environment.
      --gitlab              Build using GitLab CI (default)
      --azure               Build using Azure DevOps

    Script Debug :
      Options used for debugging the script

      --print_exc           Prints exceptions
      --timing              Prints timing information for metrics generation
      -v, --verbose         Enable verbose output
      --version             Displays the version information
```

The API for send_cobertura_to_bitbucket.py follows:

```
    usage: send_cobertura_to_bitbucket.py [-h] (--generate_data | --send_data) [--ci] [-v] [--html_base_dir HTML_BASE_DIR]
                                          [--source_root SOURCE_ROOT]
                                          vcProject

    Generate/Send coverage information to BitBucket.

    positional arguments:
      vcProject             Path to the VectorCAST Project

    optional arguments:
      -h, --help            show this help message and exit
      --generate_data       Generate data file but do not send it
      --send_data           Send previously generated data file to Bitbucket
      --ci                  Use CI licenses
      -v, --verbose         Enable verbose output for debugging or detailed reporting
      --html_base_dir HTML_BASE_DIR
                            Set the base directory of the html_reports directory. The default is the workspace directory
      --source_root SOURCE_ROOT
                            Set the absolute path for the source file in coverage reporting
```

After sending the data to BitBucket, the resulting report currently looks like this:
![](docs/images/CurrentMetricsReport.png)

# Known issues
- There's a bug in the Bitbucket Cloud Implementation that make the Markdown report look like this.  
![](docs/images/BugWithMDReader.png)
BitBucket fixed the issue in 2020 on the Data Server Version (old). It is not been fixed in the Cloud Implementation.  


# Change log
2/2026 - Initial release of bitbucket-pipelines support

# Licensing Information

The MIT License

Copyright 2026 Vector Informatik, GmbH.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

