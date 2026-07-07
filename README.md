# FFP_RC1_Build_002
//@version=6

//==================================================
// FUTURE OF FREEDOM PROJECT
// RC1 BUILD 002
//
// MASTER SOURCE
//
// Status:
// Development Release Candidate
//
// Base Release:
// RC1 Build 001
//
// Engine Versions
// ------------------------------
// Core Engine.................v1.1.0
// Trend Engine................v1.0.0
// Market Structure Engine.....v1.0.0
// Risk Engine.................v1.0.0
//
// Target Markets
// ------------------------------
// ES
// NQ
//
//==================================================

strategy(
     "Future of Freedom Project - RC1 Build 002",
     overlay = true,
     initial_capital = 100000,
     pyramiding = 0,
     commission_type = strategy.commission.percent,
     commission_value = 0.01,
     process_orders_on_close = true)

//==================================================
// INPUTS
//==================================================

//---------- Trend Engine ----------

fastEMA = input.int(
     20,
     "Fast EMA",
     minval = 1)

slowEMA = input.int(
     50,
     "Slow EMA",
     minval = 1)

//---------- Risk Engine ----------

atrLength = input.int(
     14,
     "ATR Length")

stopATR = input.float(
     2.0,
     "ATR Stop Multiplier",
     step = 0.1)

rewardRisk = input.float(
     2.0,
     "Reward / Risk",
     step = 0.1)

//---------- Trade Direction ----------

tradeLong = input.bool(
     true,
     "Enable Longs")

tradeShort = input.bool(
     true,
     "Enable Shorts")

//---------- Market Structure Engine ----------

swingLength = input.int(
     5,
     "Swing Length",
     minval = 2,
     maxval = 20)

showStructure = input.bool(
     true,
     "Show Market Structure")

showSwingLabels = input.bool(
     true,
     "Show Swing Labels")

//==================================================
// CORE ENGINE
//==================================================

// Trend Calculations

emaFast = ta.ema(close, fastEMA)
emaSlow = ta.ema(close, slowEMA)

// Risk Calculations

atr = ta.atr(atrLength)

// Trend State

bullTrend = emaFast > emaSlow
bearTrend = emaFast < emaSlow
