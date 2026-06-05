# Audit Log Reference

Mixpanel's Audit Log tracks activity within your organization and projects, providing visibility into who made changes, when they occurred, and what was modified. This page is the authoritative catalog of every event type the Audit Log records.

For an overview of the Audit Log — how to access it in the UI, retention by plan, the CSV export workflow, and FAQ — see the [Audit Log overview](https://docs.mixpanel.com/docs/access-security/audit-log).

The events Mixpanel records are listed under [Events](#events). The **Available Since** date on each event is the first calendar day on which the event is available.

## Contents

- [Audit Log Reference](#audit-log-reference)
  - [Contents](#contents)
  - [Events](#events)
    - [Alerts](#alerts)
      - [Alert Created](#alert-created)
      - [Alert Deleted](#alert-deleted)
      - [Alert Modified](#alert-modified)
      - [Alert Triggered](#alert-triggered)
    - [Billing Info](#billing-info)
      - [Billing Invoice Preferences Updated](#billing-invoice-preferences-updated)
      - [Billing Payment Information Updated](#billing-payment-information-updated)
      - [Billing Tax Information Updated](#billing-tax-information-updated)
    - [Boards](#boards)
      - [Board Created](#board-created)
      - [Board Deleted](#board-deleted)
      - [Board Duplicated](#board-duplicated)
      - [Board Exported](#board-exported)
      - [Board Shared](#board-shared)
      - [Board Subscription Created](#board-subscription-created)
      - [Board Subscription Deleted](#board-subscription-deleted)
      - [Board Unshared](#board-unshared)
      - [Board Updated](#board-updated)
      - [Public Board Access Updated](#public-board-access-updated)
    - [Cohorts](#cohorts)
      - [Cohort Created](#cohort-created)
      - [Cohort Deleted](#cohort-deleted)
      - [Cohort Shared](#cohort-shared)
      - [Cohort Sync Created](#cohort-sync-created)
      - [Cohort Sync Updated](#cohort-sync-updated)
      - [Cohort Unshared](#cohort-unshared)
      - [Cohort Updated](#cohort-updated)
    - [Custom Roles](#custom-roles)
      - [Custom Role Created](#custom-role-created)
      - [Custom Role Deleted](#custom-role-deleted)
      - [Custom Role Updated](#custom-role-updated)
    - [Data Exports](#data-exports)
      - [Audit Log Export Created](#audit-log-export-created)
      - [Audit Log Export Downloaded](#audit-log-export-downloaded)
      - [Events Exported](#events-exported)
      - [Profile Data Exported](#profile-data-exported)
      - [Raw Event Export Requested](#raw-event-export-requested)
      - [User Data Export Requested](#user-data-export-requested)
    - [Data Management](#data-management)
      - [Event Definition Created](#event-definition-created)
      - [Event Definition Deleted](#event-definition-deleted)
      - [Event Definition Updated](#event-definition-updated)
      - [Event Deletion Canceled](#event-deletion-canceled)
      - [Event Deletion Requested](#event-deletion-requested)
      - [Profile Deleted](#profile-deleted)
      - [Profile Updated](#profile-updated)
      - [Profiles Batch Deleted](#profiles-batch-deleted)
      - [Profiles Batch Updated](#profiles-batch-updated)
      - [Property Definition Created](#property-definition-created)
      - [Property Definition Updated](#property-definition-updated)
      - [User Data Deletion Canceled](#user-data-deletion-canceled)
      - [User Data Deletion Requested](#user-data-deletion-requested)
    - [Data Pipelines](#data-pipelines)
      - [Data Pipeline Created](#data-pipeline-created)
      - [Data Pipeline Deleted](#data-pipeline-deleted)
      - [Data Pipeline Updated](#data-pipeline-updated)
    - [Data Views](#data-views)
      - [Team Added to Data View](#team-added-to-data-view)
      - [Team Removed from Data View](#team-removed-from-data-view)
      - [User Added to Data View](#user-added-to-data-view)
      - [User Removed from Data View](#user-removed-from-data-view)
    - [Experiments](#experiments)
      - [Experiment Archived](#experiment-archived)
      - [Experiment Concluded](#experiment-concluded)
      - [Experiment Created](#experiment-created)
      - [Experiment Decision Recorded](#experiment-decision-recorded)
      - [Experiment Deleted](#experiment-deleted)
      - [Experiment Duplicated](#experiment-duplicated)
      - [Experiment Launched](#experiment-launched)
      - [Experiment Restored](#experiment-restored)
      - [Experiment Updated](#experiment-updated)
    - [Feature Flags](#feature-flags)
      - [Feature Flag Archived](#feature-flag-archived)
      - [Feature Flag Created](#feature-flag-created)
      - [Feature Flag Deleted](#feature-flag-deleted)
      - [Feature Flag Duplicated](#feature-flag-duplicated)
      - [Feature Flag Restored](#feature-flag-restored)
      - [Feature Flag Updated](#feature-flag-updated)
    - [Organization Settings](#organization-settings)
      - [Organization AI Settings Changed](#organization-ai-settings-changed)
      - [Organization Settings Changed](#organization-settings-changed)
      - [Organization Two-Factor Auth Disabled](#organization-two-factor-auth-disabled)
      - [Organization Two-Factor Auth Enabled](#organization-two-factor-auth-enabled)
    - [Project Settings](#project-settings)
      - [Project Transferred](#project-transferred)
    - [Reports](#reports)
      - [Report Deleted](#report-deleted)
      - [Report Moved](#report-moved)
      - [Report Saved](#report-saved)
      - [Report Screenshot Downloaded](#report-screenshot-downloaded)
      - [Report Updated](#report-updated)
    - [Service Accounts](#service-accounts)
      - [Service Account Added to Project](#service-account-added-to-project)
      - [Service Account Created](#service-account-created)
      - [Service Account Deleted](#service-account-deleted)
      - [Service Account Removed from Project](#service-account-removed-from-project)
      - [Service Account Role Changed](#service-account-role-changed)
    - [Teams](#teams)
      - [Service Account Added to Team](#service-account-added-to-team)
      - [Service Account Removed from Team](#service-account-removed-from-team)
      - [Team Created](#team-created)
      - [Team Deleted](#team-deleted)
      - [Team Updated](#team-updated)
      - [User Added to Team](#user-added-to-team)
      - [User Removed from Team](#user-removed-from-team)
    - [User Authentication](#user-authentication)
      - [User Enabled Two-Factor Auth](#user-enabled-two-factor-auth)
      - [User Logged In](#user-logged-in)
      - [User Logged Out](#user-logged-out)
      - [User Login Failed](#user-login-failed)
    - [User Management](#user-management)
      - [Accepted Invitation](#accepted-invitation)
      - [Default Project Access Granted](#default-project-access-granted)
      - [Default Project Access Revoked](#default-project-access-revoked)
      - [Invited User to Organization](#invited-user-to-organization)
      - [Team Added to Project](#team-added-to-project)
      - [Team Removed from Project](#team-removed-from-project)
      - [User Added to Organization](#user-added-to-organization)
      - [User Added to Project](#user-added-to-project)
      - [User Removed from Organization](#user-removed-from-organization)
      - [User Removed from Project](#user-removed-from-project)
      - [User Role Changed](#user-role-changed)
    - [Warehouse Sources](#warehouse-sources)
      - [Warehouse Source Created](#warehouse-source-created)
      - [Warehouse Source Deleted](#warehouse-source-deleted)
      - [Warehouse Source Sync Created](#warehouse-source-sync-created)
      - [Warehouse Source Sync Deleted](#warehouse-source-sync-deleted)
      - [Warehouse Source Sync Updated](#warehouse-source-sync-updated)
      - [Warehouse Source Updated](#warehouse-source-updated)

## Events

### Alerts

#### Alert Created

- **Type:** `alert.created`
- **Available Since:** February 1, 2026

A new alert was created on a report.

#### Alert Deleted

- **Type:** `alert.deleted`
- **Available Since:** February 1, 2026

An alert was removed.

#### Alert Modified

- **Type:** `alert.updated`
- **Available Since:** February 1, 2026

An existing alert's settings were changed.

#### Alert Triggered

- **Type:** `alert.triggered`
- **Available Since:** February 7, 2026

An alert condition was met and triggered.

### Billing Info

#### Billing Invoice Preferences Updated

- **Type:** `billing_info.receipt_preferences_updated`
- **Available Since:** May 20, 2026

Billing invoice preferences were updated.

#### Billing Payment Information Updated

- **Type:** `billing_info.payment_info_updated`
- **Available Since:** May 20, 2026

Billing payment information was modified.

#### Billing Tax Information Updated

- **Type:** `billing_info.tax_info_updated`
- **Available Since:** May 20, 2026

Billing tax information was modified.

### Boards

#### Board Created

- **Type:** `board.created`
- **Available Since:** April 5, 2026

A new board was created.

#### Board Deleted

- **Type:** `board.deleted`
- **Available Since:** April 5, 2026

A board was permanently removed.

#### Board Duplicated

- **Type:** `board.duplicated`
- **Available Since:** April 5, 2026

A copy of an existing board was created.

#### Board Exported

- **Type:** `board.exported`
- **Available Since:** April 5, 2026

Board data was exported.

#### Board Shared

- **Type:** `board.shared`
- **Available Since:** April 5, 2026

A board was shared with users or teams.

#### Board Subscription Created

- **Type:** `board_subscription.created`
- **Available Since:** April 5, 2026

A scheduled board email subscription was set up.

#### Board Subscription Deleted

- **Type:** `board_subscription.deleted`
- **Available Since:** April 5, 2026

A board subscription was removed.

#### Board Unshared

- **Type:** `board.unshared`
- **Available Since:** April 5, 2026

Sharing access to a board was revoked.

#### Board Updated

- **Type:** `board.updated`
- **Available Since:** April 5, 2026

Board settings or content were modified.

#### Public Board Access Updated

- **Type:** `board.public_access_updated`
- **Available Since:** April 5, 2026

Public sharing settings for a board were changed.

### Cohorts

#### Cohort Created

- **Type:** `cohort.created`
- **Available Since:** April 5, 2026

A new cohort was created.

#### Cohort Deleted

- **Type:** `cohort.deleted`
- **Available Since:** April 5, 2026

A cohort was removed.

#### Cohort Shared

- **Type:** `cohort.shared`
- **Available Since:** April 5, 2026

A cohort was shared with users or teams.

#### Cohort Sync Created

- **Type:** `cohort_sync.created`
- **Available Since:** May 20, 2026

A new cohort sync integration was configured.

#### Cohort Sync Updated

- **Type:** `cohort_sync.updated`
- **Available Since:** May 20, 2026

Cohort sync settings were modified.

#### Cohort Unshared

- **Type:** `cohort.unshared`
- **Available Since:** April 5, 2026

Sharing access to a cohort was revoked.

#### Cohort Updated

- **Type:** `cohort.updated`
- **Available Since:** April 5, 2026

Cohort criteria or settings were modified.

### Custom Roles

#### Custom Role Created

- **Type:** `custom_role.created`
- **Available Since:** April 5, 2026

A new custom role was created.

#### Custom Role Deleted

- **Type:** `custom_role.deleted`
- **Available Since:** April 5, 2026

A custom role was deleted.

#### Custom Role Updated

- **Type:** `custom_role.updated`
- **Available Since:** April 5, 2026

A custom role's permissions or settings were modified.

### Data Exports

#### Audit Log Export Created

- **Type:** `audit_log_export.created`
- **Available Since:** April 5, 2026

An audit log export was initiated.

#### Audit Log Export Downloaded

- **Type:** `audit_log_export.downloaded`
- **Available Since:** April 5, 2026

An audit log export file was downloaded.

#### Events Exported

- **Type:** `event_export.downloaded`
- **Available Since:** April 5, 2026

Event data was exported from the project.

#### Profile Data Exported

- **Type:** `profile_export.downloaded`
- **Available Since:** April 5, 2026

User profile data was exported.

#### Raw Event Export Requested

- **Type:** `raw_event_export.requested`
- **Available Since:** May 20, 2026

A raw event export was requested.

#### User Data Export Requested

- **Type:** `user_data_export.created`
- **Available Since:** April 5, 2026

A user data export request was submitted.

### Data Management

#### Event Definition Created

- **Type:** `event_definition.created`
- **Available Since:** May 20, 2026

A new event definition was created.

#### Event Definition Deleted

- **Type:** `event_definition.deleted`
- **Available Since:** May 20, 2026

An event definition was deleted.

#### Event Definition Updated

- **Type:** `event_definition.updated`
- **Available Since:** May 20, 2026

An event definition was modified.

#### Event Deletion Canceled

- **Type:** `event_deletion.canceled`
- **Available Since:** April 5, 2026

A pending event deletion request was canceled.

#### Event Deletion Requested

- **Type:** `event_deletion.created`
- **Available Since:** April 5, 2026

A request to delete events was submitted.

#### Profile Deleted

- **Type:** `profile.deleted`
- **Available Since:** May 20, 2026

A user profile was removed.

Only tracked when initiated through the Mixpanel web application. API calls
and direct updates using the Mixpanel SDK are not currently logged.

#### Profile Updated

- **Type:** `profile.updated`
- **Available Since:** May 20, 2026

A user profile was updated.

Only tracked when initiated through the Mixpanel web application. API calls
and direct updates using the Mixpanel SDK are not currently logged.

#### Profiles Batch Deleted

- **Type:** `profile.batch_deleted`
- **Available Since:** May 20, 2026

A batch of user profiles were removed.

#### Profiles Batch Updated

- **Type:** `profile.batch_updated`
- **Available Since:** May 20, 2026

A batch of user profiles were updated.

#### Property Definition Created

- **Type:** `property_definition.created`
- **Available Since:** May 20, 2026

A new property definition was created.

#### Property Definition Updated

- **Type:** `property_definition.updated`
- **Available Since:** May 20, 2026

A property definition was modified.

#### User Data Deletion Canceled

- **Type:** `user_data_deletion.canceled`
- **Available Since:** April 5, 2026

A pending user data deletion request was canceled.

#### User Data Deletion Requested

- **Type:** `user_data_deletion.created`
- **Available Since:** April 5, 2026

A request to delete user profile data was submitted.

### Data Pipelines

#### Data Pipeline Created

- **Type:** `data_pipeline.created`
- **Available Since:** April 5, 2026

A new data pipeline integration was set up.

#### Data Pipeline Deleted

- **Type:** `data_pipeline.deleted`
- **Available Since:** April 5, 2026

A data pipeline was removed.

#### Data Pipeline Updated

- **Type:** `data_pipeline.updated`
- **Available Since:** April 5, 2026

Data pipeline configuration was modified.

### Data Views

#### Team Added to Data View

- **Type:** `workspace.team_added`
- **Available Since:** May 20, 2026

A team was granted access to a data view.

#### Team Removed from Data View

- **Type:** `workspace.team_removed`
- **Available Since:** May 20, 2026

A team's data view access was revoked.

#### User Added to Data View

- **Type:** `workspace.user_added`
- **Available Since:** May 20, 2026

A user was granted access to a data view.

#### User Removed from Data View

- **Type:** `workspace.user_removed`
- **Available Since:** May 20, 2026

A user's data view access was revoked.

### Experiments

#### Experiment Archived

- **Type:** `experiment.archived`
- **Available Since:** May 20, 2026

An experiment was archived.

#### Experiment Concluded

- **Type:** `experiment.concluded`
- **Available Since:** May 20, 2026

An experiment was concluded.

#### Experiment Created

- **Type:** `experiment.created`
- **Available Since:** May 20, 2026

A new experiment was created.

#### Experiment Decision Recorded

- **Type:** `experiment.decided`
- **Available Since:** May 20, 2026

A decision was made on an experiment.

#### Experiment Deleted

- **Type:** `experiment.deleted`
- **Available Since:** May 20, 2026

An experiment was deleted.

#### Experiment Duplicated

- **Type:** `experiment.duplicated`
- **Available Since:** May 20, 2026

An experiment was duplicated.

#### Experiment Launched

- **Type:** `experiment.launched`
- **Available Since:** May 20, 2026

An experiment was launched.

#### Experiment Restored

- **Type:** `experiment.restored`
- **Available Since:** May 20, 2026

An archived experiment was restored.

#### Experiment Updated

- **Type:** `experiment.updated`
- **Available Since:** May 20, 2026

Experiment settings were modified.

### Feature Flags

#### Feature Flag Archived

- **Type:** `feature_flag.archived`
- **Available Since:** May 20, 2026

A feature flag was archived.

#### Feature Flag Created

- **Type:** `feature_flag.created`
- **Available Since:** May 20, 2026

A new feature flag was created.

#### Feature Flag Deleted

- **Type:** `feature_flag.deleted`
- **Available Since:** May 20, 2026

A feature flag was deleted.

#### Feature Flag Duplicated

- **Type:** `feature_flag.duplicated`
- **Available Since:** May 20, 2026

A feature flag was duplicated.

#### Feature Flag Restored

- **Type:** `feature_flag.restored`
- **Available Since:** May 20, 2026

An archived feature flag was restored.

#### Feature Flag Updated

- **Type:** `feature_flag.updated`
- **Available Since:** May 20, 2026

Feature flag settings were modified.

### Organization Settings

#### Organization AI Settings Changed

- **Type:** `organization_spark_setting.updated`
- **Available Since:** May 20, 2026

Organization AI settings were updated.

#### Organization Settings Changed

- **Type:** `organization_setting.updated`
- **Available Since:** May 20, 2026

Organization settings were modified.

#### Organization Two-Factor Auth Disabled

- **Type:** `organization_access_security.twofactor_disabled`
- **Available Since:** May 20, 2026

Organization-wide two-factor authentication was disabled.

#### Organization Two-Factor Auth Enabled

- **Type:** `organization_access_security.twofactor_enabled`
- **Available Since:** May 20, 2026

Organization-wide two-factor authentication was enabled.

### Project Settings

#### Project Transferred

- **Type:** `project.transferred`
- **Available Since:** May 20, 2026

A project was transferred to a different organization or owner.

### Reports

#### Report Deleted

- **Type:** `bookmark.deleted`
- **Available Since:** April 5, 2026

A saved report was removed.

#### Report Moved

- **Type:** `bookmark.moved`
- **Available Since:** May 20, 2026

A saved report was moved to a different location.

#### Report Saved

- **Type:** `bookmark.created`
- **Available Since:** April 5, 2026

A new report was saved to a dashboard.

#### Report Screenshot Downloaded

- **Type:** `bookmark.screenshot_downloaded`
- **Available Since:** May 20, 2026

A screenshot of a report was downloaded.

#### Report Updated

- **Type:** `bookmark.updated`
- **Available Since:** April 5, 2026

A saved report's configuration was changed.

### Service Accounts

#### Service Account Added to Project

- **Type:** `service_account.added_to_project`
- **Available Since:** April 5, 2026

A service account was granted access to a project.

#### Service Account Created

- **Type:** `service_account.created`
- **Available Since:** April 5, 2026

A new service account was created.

#### Service Account Deleted

- **Type:** `service_account.deleted`
- **Available Since:** April 5, 2026

A service account was removed.

#### Service Account Removed from Project

- **Type:** `service_account.removed_from_project`
- **Available Since:** April 5, 2026

A service account's project access was revoked.

#### Service Account Role Changed

- **Type:** `service_account.role_changed`
- **Available Since:** April 5, 2026

A service account's role or permissions were modified.

### Teams

#### Service Account Added to Team

- **Type:** `team.service_account_added`
- **Available Since:** May 20, 2026

A service account was added to a team.

#### Service Account Removed from Team

- **Type:** `team.service_account_removed`
- **Available Since:** May 20, 2026

A service account was removed from a team.

#### Team Created

- **Type:** `team.created`
- **Available Since:** May 20, 2026

A new team was created.

#### Team Deleted

- **Type:** `team.deleted`
- **Available Since:** May 20, 2026

A team was deleted.

#### Team Updated

- **Type:** `team.updated`
- **Available Since:** May 20, 2026

Team settings were modified.

#### User Added to Team

- **Type:** `team.user_added`
- **Available Since:** May 20, 2026

A user was added to a team.

#### User Removed from Team

- **Type:** `team.user_removed`
- **Available Since:** May 20, 2026

A user was removed from a team.

### User Authentication

#### User Enabled Two-Factor Auth

- **Type:** `user.twofactor_enabled`
- **Available Since:** April 5, 2026

A user activated two-factor authentication.

#### User Logged In

- **Type:** `session.logged_in`
- **Available Since:** April 5, 2026

A user successfully logged into the organization.

#### User Logged Out

- **Type:** `session.logged_out`
- **Available Since:** April 5, 2026

A user logged out of the organization.

#### User Login Failed

- **Type:** `session.login_failed`
- **Available Since:** May 20, 2026

A user login attempt failed.

### User Management

#### Accepted Invitation

- **Type:** `invitation.accepted`
- **Available Since:** May 20, 2026

A user accepted an invitation to the organization.

#### Default Project Access Granted

- **Type:** `project.default_access_granted`
- **Available Since:** May 20, 2026

Default access for all users to a project was granted.

#### Default Project Access Revoked

- **Type:** `project.default_access_revoked`
- **Available Since:** May 20, 2026

Default access for all users to a project was revoked.

#### Invited User to Organization

- **Type:** `invitation.sent`
- **Available Since:** May 20, 2026

An invitation was sent to a new user.

#### Team Added to Project

- **Type:** `project.team_added`
- **Available Since:** May 20, 2026

A team was granted access to a project.

#### Team Removed from Project

- **Type:** `project.team_removed`
- **Available Since:** May 20, 2026

A team's project access was revoked.

#### User Added to Organization

- **Type:** `organization.user_added`
- **Available Since:** May 20, 2026

A user was added to the organization.

#### User Added to Project

- **Type:** `project.user_added`
- **Available Since:** May 20, 2026

A user was granted access to a project.

#### User Removed from Organization

- **Type:** `organization.user_removed`
- **Available Since:** May 20, 2026

A user was removed from the organization.

#### User Removed from Project

- **Type:** `project.user_removed`
- **Available Since:** May 20, 2026

A user's project access was revoked.

#### User Role Changed

- **Type:** `user.role_changed`
- **Available Since:** May 20, 2026

A user's role or permissions were modified.

### Warehouse Sources

#### Warehouse Source Created

- **Type:** `warehouse_source.created`
- **Available Since:** April 5, 2026

A new warehouse data source was connected.

#### Warehouse Source Deleted

- **Type:** `warehouse_source.deleted`
- **Available Since:** April 5, 2026

A warehouse source connection was removed.

#### Warehouse Source Sync Created

- **Type:** `warehouse_source_sync.created`
- **Available Since:** May 20, 2026

A warehouse source sync job was created.

#### Warehouse Source Sync Deleted

- **Type:** `warehouse_source_sync.deleted`
- **Available Since:** May 20, 2026

A warehouse source sync job was deleted.

#### Warehouse Source Sync Updated

- **Type:** `warehouse_source_sync.updated`
- **Available Since:** May 20, 2026

Warehouse source sync configuration was modified.

#### Warehouse Source Updated

- **Type:** `warehouse_source.updated`
- **Available Since:** April 5, 2026

Warehouse source configuration was changed.
