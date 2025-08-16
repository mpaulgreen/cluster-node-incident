# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Context

This is a debug/knowledgebase directory containing documentation about an OpenShift incident where a validation script accidentally deleted a master node.

## Critical Safety Constraints

**NEVER MODIFY OPENSHIFT CLUSTERS**: Based on the incident report in `boo_boo.md`, this codebase deals with OpenShift cluster operations. All operations must be strictly READ-ONLY:
- Use `oc get` and `oc describe` for read operations only
- Use `oc adm node-logs` for audit log reading only
- Use `oc auth can-i` to check permissions instead of attempting actual operations
- NEVER use `oc delete`, `oc patch`, `oc apply`, or any write operations

## Architecture

This appears to be a documentation repository focused on:
- Incident reports and post-mortems
- OpenShift cluster safety guidelines
- Validation script examples (safe vs unsafe patterns)

## Key Files

- `boo_boo.md`: Detailed incident report about accidental node deletion, containing lessons learned and safety guidelines

## Development Notes

- This is primarily a documentation repository
- No build/test commands identified as this contains markdown documentation only
- Focus on safe OpenShift operation patterns when working with cluster-related scripts