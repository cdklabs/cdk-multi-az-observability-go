![Build Workflow](https://github.com/cdklabs/cdk-multi-az-observability/actions/workflows/build.yml/badge.svg) ![Release Workflow](https://github.com/cdklabs/cdk-multi-az-observability/actions/workflows/release.yml/badge.svg) ![GitHub Release](https://img.shields.io/github/v/release/cdklabs/cdk-multi-az-observability?include_prereleases&sort=semver&logo=github&label=version)

# multi-az-observability

This is a CDK construct for multi-AZ observability to help detect single-AZ impairments. This is currently an `alpha` version, but is being used in the AWS [Advanced Multi-AZ Resilience Patterns](https://catalog.workshops.aws/multi-az-gray-failures/en-US) workshop.

There is a lot of available information to think through and combine to provide signals about single-AZ impact. To simplify the setup and use reasonable defaults, this construct (available in [TypeScript](https://www.npmjs.com/package/@cdklabs/multi-az-observability), [Go](https://github.com/cdklabs/cdk-multi-az-observability-go), [Python](https://pypi.org/project/cdklabs.multi-az-observability/), [.NET](https://www.nuget.org/packages/Cdklabs.MultiAZObservability), and [Java](https://central.sonatype.com/artifact/io.github.cdklabs/cdk-multi-az-observability)) sets up the necessary observability. To use the CDK construct, you first define your service like this:

```go
service := cdklabsmultiazobservability.NewService(&ServiceProps{
	serviceName: jsii.String("test"),
	availabilityZoneNames: vpc.AvailabilityZones,
	baseUrl: jsii.String("http://www.example.com"),
	faultCountThreshold: jsii.Number(25),
	period: awscdk.Duration_Seconds(jsii.Number(60)),
	loadBalancer: loadBalancer,
	targetGroups: []ITargetGroup{
		targetGroup1,
		targetGroup2,
	},
	defaultAvailabilityMetricDetails: *cdklabsmultiazobservability.NewServiceAvailabilityMetricDetails(&ServiceAvailabilityMetricDetailsProps{
		metricNamespace: jsii.String("front-end/metrics"),
		successMetricNames: []*string{
			jsii.String("Success"),
		},
		faultMetricNames: []*string{
			jsii.String("Fault"),
			jsii.String("Error"),
		},
		alarmStatistic: jsii.String("Sum"),
		unit: awscdk.Unit_COUNT,
		period: awscdk.Duration_*Seconds(jsii.Number(60)),
		evaluationPeriods: jsii.Number(5),
		datapointsToAlarm: jsii.Number(3),
		successAlarmThreshold: jsii.Number(99.9),
		faultAlarmThreshold: jsii.Number(0.1),
		graphedFaultStatistics: []*string{
			jsii.String("Sum"),
		},
		graphedSuccessStatistics: []*string{
			jsii.String("Sum"),
		},
	}),
	defaultLatencyMetricDetails: *cdklabsmultiazobservability.NewServiceLatencyMetricDetails(&ServiceLatencyMetricDetailsProps{
		metricNamespace: jsii.String("front-end/metrics"),
		successMetricNames: []*string{
			jsii.String("SuccessLatency"),
		},
		faultMetricNames: []*string{
			jsii.String("FaultLatency"),
		},
		alarmStatistic: jsii.String("p99"),
		unit: awscdk.Unit_MILLISECONDS,
		period: awscdk.Duration_*Seconds(jsii.Number(60)),
		evaluationPeriods: jsii.Number(5),
		datapointsToAlarm: jsii.Number(3),
		successAlarmThreshold: awscdk.Duration_Millis(jsii.Number(150)),
		graphedFaultStatistics: []*string{
			jsii.String("p99"),
		},
		graphedSuccessStatistics: []*string{
			jsii.String("p50"),
			jsii.String("p99"),
			jsii.String("tm99"),
		},
	}),
	defaultContributorInsightRuleDetails: *cdklabsmultiazobservability.NewContributorInsightRuleDetails(&ContributorInsightRuleDetailsProps{
		successLatencyMetricJsonPath: jsii.String("$.SuccessLatency"),
		faultMetricJsonPath: jsii.String("$.Faults"),
		operationNameJsonPath: jsii.String("$.Operation"),
		instanceIdJsonPath: jsii.String("$.InstanceId"),
		availabilityZoneIdJsonPath: jsii.String("$.AZ-ID"),
		logGroups: []ILogGroup{
			logGroup,
		},
	}),
	canaryTestProps: &AddCanaryTestProps{
		requestCount: jsii.Number(10),
		schedule: jsii.String("rate(1 minute)"),
		loadBalancer: loadBalancer,
		networkConfiguration: &NetworkConfigurationProps{
			vpc: vpc,
			subnetSelection: &SubnetSelection{
				SubnetType: awscdk.SubnetType_PRIVATE_ISOLATED,
			},
		},
	},
	minimumUnhealthyTargets: &MinimumUnhealthyTargets{
		percentage: jsii.Number(0.1),
	},
})

rideOperation := map[string]interface{}{
	"operationName": jsii.String("ride"),
	"service": service,
	"path": jsii.String("/ride"),
	"critical": jsii.Boolean(true),
	"httpMethods": []*string{
		jsii.String("GET"),
	},
	"serverSideContributorInsightRuleDetails": cdklabsmultiazobservability.NewContributorInsightRuleDetails(&ContributorInsightRuleDetailsProps{
		"logGroups": []ILogGroup{
			logGroup,
		},
		"successLatencyMetricJsonPath": jsii.String("$.SuccessLatency"),
		"faultMetricJsonPath": jsii.String("$.Faults"),
		"operationNameJsonPath": jsii.String("$.Operation"),
		"instanceIdJsonPath": jsii.String("$.InstanceId"),
		"availabilityZoneIdJsonPath": jsii.String("$.AZ-ID"),
	}),
	"serverSideAvailabilityMetricDetails": cdklabsmultiazobservability.NewOperationAvailabilityMetricDetails(&OperationAvailabilityMetricDetailsProps{
		"operationName": jsii.String("ride"),
		"metricDimensions": *cdklabsmultiazobservability.NewMetricDimensions(map[string]*string{
			"Operation": jsii.String("ride"),
		}, jsii.String("AZ-ID"), jsii.String("Region")),
	}, service.defaultAvailabilityMetricDetails),
	"serverSideLatencyMetricDetails": cdklabsmultiazobservability.NewOperationLatencyMetricDetails(&OperationLatencyMetricDetailsProps{
		"operationName": jsii.String("ride"),
		"metricDimensions": *cdklabsmultiazobservability.NewMetricDimensions(map[string]*string{
			"Operation": jsii.String("ride"),
		}, jsii.String("AZ-ID"), jsii.String("Region")),
	}, service.defaultLatencyMetricDetails),
}

payOperation := map[string]interface{}{
	"operationName": jsii.String("pay"),
	"service": service,
	"path": jsii.String("/pay"),
	"critical": jsii.Boolean(true),
	"httpMethods": []*string{
		jsii.String("GET"),
	},
	"serverSideContributorInsightRuleDetails": cdklabsmultiazobservability.NewContributorInsightRuleDetails(&ContributorInsightRuleDetailsProps{
		"logGroups": []ILogGroup{
			logGroup,
		},
		"successLatencyMetricJsonPath": jsii.String("$.SuccessLatency"),
		"faultMetricJsonPath": jsii.String("$.Faults"),
		"operationNameJsonPath": jsii.String("$.Operation"),
		"instanceIdJsonPath": jsii.String("$.InstanceId"),
		"availabilityZoneIdJsonPath": jsii.String("$.AZ-ID"),
	}),
	"serverSideAvailabilityMetricDetails": cdklabsmultiazobservability.NewOperationAvailabilityMetricDetails(&OperationAvailabilityMetricDetailsProps{
		"operationName": jsii.String("pay"),
		"metricDimensions": *cdklabsmultiazobservability.NewMetricDimensions(map[string]*string{
			"Operation": jsii.String("ride"),
		}, jsii.String("AZ-ID"), jsii.String("Region")),
	}, service.defaultAvailabilityMetricDetails),
	"serverSideLatencyMetricDetails": cdklabsmultiazobservability.NewOperationLatencyMetricDetails(&OperationLatencyMetricDetailsProps{
		"operationName": jsii.String("pay"),
		"metricDimensions": *cdklabsmultiazobservability.NewMetricDimensions(map[string]*string{
			"Operation": jsii.String("ride"),
		}, jsii.String("AZ-ID"), jsii.String("Region")),
	}, service.defaultLatencyMetricDetails),
}

service.addOperation(rideOperation)
service.addOperation(payOperation)
```

Then you provide that service definition to the CDK construct.

```go
cdklabsmultiazobservability.NewInstrumentedServiceMultiAZObservability(stack, jsii.String("MAZObservability"), &InstrumentedServiceMultiAZObservabilityProps{
	createDashboards: jsii.Boolean(true),
	service: service,
	interval: awscdk.Duration_Minutes(jsii.Number(60)),
})
```

You define some characteristics of the service, default values for metrics and alarms, and then add operations as well as any overrides for default values that you need. The construct can also automatically create synthetic canaries that test each operation with a very simple HTTP check, or you can configure your own synthetics and just tell the construct about the metric details and optionally log files. This creates metrics, alarms, and dashboards that can be used to detect single-AZ impact. You can access these alarms from the `multiAvailabilityZoneObservability` object and use them in your CDK project to start automation, send SNS notifications, or incorporate in your own dashboards.

If you don't have service specific logs and custom metrics with per-AZ dimensions, you can still use the construct to evaluate ALB and/or NAT Gateway metrics to find single AZ impairments.

```go
cdklabsmultiazobservability.NewBasicServiceMultiAZObservability(stack, jsii.String("MAZObservability"), &BasicServiceMultiAZObservabilityProps{
	applicationLoadBalancerProps: &ApplicationLoadBalancerDetectionProps{
		albTargetGroupMap: []AlbTargetGroupMap{
			&AlbTargetGroupMap{
				applicationLoadBalancer: awscdk.NewApplicationLoadBalancer(stack, jsii.String("alb"), &ApplicationLoadBalancerProps{
					Vpc: vpc,
					CrossZoneEnabled: jsii.Boolean(true),
				}),
				targetGroups: []ITargetGroup{
					targetGroup1,
					targetGroup2,
				},
			},
		},
		faultCountPercentThreshold: jsii.Number(1),
		latencyStatistic: awscdk.Stats_Percentile(jsii.Number(99)),
		latencyThreshold: awscdk.Duration_Millis(jsii.Number(200)),
		latencyOutlierAlgorithm: *cdklabsmultiazobservability.ApplicationLoadBalancerLatencyOutlierAlgorithm_STATIC,
		latencyOutlierThreshold: jsii.Number(45),
	},
	natGatewayProps: &NatGatewayDetectionProps{
		natGateways: map[string][]CfnNatGateway{
			"us-east-1a": []CfnNatGateway{
				natGateway1,
			},
			"us-east-1b": []CfnNatGateway{
				natGateway2,
			},
			"us-east-1c": []CfnNatGateway{
				natGateway3,
			},
		},
		packetLossPercentThreshold: jsii.Number(0.01),
	},
	serviceName: jsii.String("test"),
	period: awscdk.Duration_Seconds(jsii.Number(60)),
	createDashboard: jsii.Boolean(true),
	evaluationPeriods: jsii.Number(5),
	datapointsToAlarm: jsii.Number(3),
})
```

If you provide a load balancer, the construct assumes it is deployed in each AZ of the VPC the load balancer is associated with and will look for HTTP metrics using those AZs as dimensions.

Both options support running workloads on EC2, ECS, Lambda, and EKS.
