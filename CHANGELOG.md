# Unreleased

4.5.1
-----
* Updated to use Jitsi pattern 4.5.1 CloudFormation template. Fixes recording (`ENABLE_RECORDING=1`), which failed on 4.5.0 ("Failed to join the call"), and `stop.sh` now stops Jibri, Jigasi, the transcriber and Etherpad. Updating the stack replaces the instance. If you enabled recording on 4.5.0 or earlier, see the Jibri password rotation steps in the pattern README
* No new or changed template parameters or outputs; no module variable changes
* See the pattern CHANGELOG for details: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-jitsi/blob/main/CHANGELOG.md

4.5.0
-----
* Updated to use Jitsi pattern 4.5.0 CloudFormation template (Jitsi stable-11653; Debian 13 base image, so the default SSH user is now `admin` instead of `ubuntu`)
* Fixes the video bridge advertising only one load balancer address after an instance replacement, and Jibri logging its passwords when recording is enabled
* No new or changed template parameters or outputs; no module variable changes
* See the pattern CHANGELOG for details: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-jitsi/blob/main/CHANGELOG.md

4.4.0
-----
* Updated to use Jitsi pattern 4.4.0 CloudFormation template

4.3.0
-----
* Updated to use Jitsi pattern 4.3.0 CloudFormation template (Jitsi stable-11248; NLB UDP target groups now report healthy; Lambda runtime python3.13)

4.2.0
-----
* Updated to use Jitsi pattern 4.2.0 CloudFormation template (Jitsi stable-11031)

4.1.1
-----
* Updated to use Jitsi pattern 4.1.1 CloudFormation template (Ubuntu 24.04, Jitsi stable-10888, FOSSonCloud rebranding)
* Added `asg_disk_usage_alarm_threshold` variable

4.0.0
-----
* Initial Terraform module release
