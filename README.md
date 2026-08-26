# app-src-main-java-com-apex-assistant-ui-theme-Theme.1-
package com.apex.assistant.ui.theme

import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.runtime.Composable

private val ApexColorScheme = darkColorScheme(
    primary = ApexRed,
    secondary = ApexRedGlow,
    background = ApexBlack,
    surface = ApexBlackElevated,
    onPrimary = ApexWhite,
    onBackground = ApexWhite,
    onSurface = ApexWhite,
    error = ApexRedGlow
)

@Composable
fun ApexTheme(
    darkTheme: Boolean = true,
    content: @Composable () -> Unit
) {
    MaterialTheme(
        colorScheme = ApexColorScheme,
        typography = ApexTypography,
        content = content
    )
}
