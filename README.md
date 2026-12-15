# GitLab CI/CD — Acceptance Testing Module

## Module Overview

The Acceptance Testing module builds on the existing Build module and introduces acceptance testing in a GitLab CI/CD pipeline. It explains how jobs share outputs, how artifacts and cache work, and how to verify that a Docker-based application runs correctly.

The module combines theoretical concepts with a practical lab using the existing Alpine Hello project.

## Part 1 — Theory

The theoretical part explains the key concepts needed to understand how acceptance testing works in a CI/CD pipeline.

Topics covered include:

- **Parallel Jobs:** Understanding how jobs can run independently or in parallel when the pipeline configuration allows it.
- **Job Isolation:** Understanding why files created by one job are not automatically available in another job.
- **Artifacts:** Understanding how files produced by a job can be saved and transferred to subsequent jobs.
- **Cache:** Understanding how dependencies and reusable files can be retained to reduce repeated work.
- **Artifacts vs Cache:** Understanding that artifacts transfer job outputs, while cache is intended to speed up subsequent jobs.
- **Acceptance Testing:** Understanding how to check that the built application works as expected.

## Part 2 — Practical Lab

The practical lab extends the existing Alpine Hello project and its GitLab CI/CD pipeline.

### Practical Objectives

By completing the lab, you will work towards the following objectives:

- Start from the existing Build pipeline and extend it for acceptance testing.
- Run an initial test without artifacts and observe why the required Docker image is unavailable to the next job.
- Modify the pipeline to save the Docker image as a TAR file artifact.
- Transfer the artifact from the build job to the acceptance test job.
- Load the Docker image from the TAR file and run the container.
- Use `curl` to check the application endpoint and verify that it responds as expected.
- Review pipeline results and understand how artifacts allow jobs to exchange build outputs.

The lab demonstrates why a successful build alone is not sufficient: the next job must receive the required output before it can test the running application.

## Practical Lab Documentation

The complete lab documents are available for download directly from this GitHub repository.

- [Download the Practical Lab — PDF](GitLab%20CI_Practical%20Lab_Acceptance%20Test.pdf)
- [Download the Practical Lab — Word Document](GitLab%20CI_Practical%20Lab_Acceptance%20Test.docx)

The detailed implementation steps and solutions are provided in the downloadable documents. Follow the practical instructions to reproduce the pipeline changes, transfer the Docker image, and validate the application.

## Learning Outcome

At the end of this module, you should understand the difference between artifacts and cache, why jobs cannot automatically access one another's files, and how to use artifacts to transfer a Docker image between pipeline jobs for acceptance testing.

## Author

Tsebaze
