# Reproducible Research - Course Project 1

## Introduction
This project analyzes activity monitoring data collected from a personal activity monitoring device. It explores total steps per day, daily activity patterns, missing values imputation, and weekday vs weekend differences.

## Loading and preprocessing
Data loaded from activity.csv. Date converted to Date format.

## What is mean total number of steps taken per day?
- Mean total steps per day: 10766.19
- Median total steps per day: 10765
- Histogram of total steps per day created.

## What is the average daily activity pattern?
- Average steps per 5-minute interval calculated and plotted.
- Interval with maximum average steps: 835

## Imputing missing values
- Total missing values in steps: 2304
- Missing values filled using mean for that 5-minute interval.
- After imputation, Mean: 10766.19, Median: 10766
- Histogram of filled data created.

## Weekday vs Weekend differences
- Day type added as weekday/weekend factor.
- Panel plot created using lattice to compare activity patterns.

## Files
- PA1_template.Rmd - R Markdown source
- PA1_template.md - Markdown output in
- 
