The `-a` / `--auto-correct` option makes RuboCop correct a number of offences automatically. A number of cops already support this feature, but more remain to be implemented.

# Current status

A division of cops into categories based on the revision
```
commit d4639d03ac877db020044bd2f77ba5b933925f28
Author: Bozhidar Batsov <bozhidar@tradeo.com>
Date:   Thu Feb 27 11:56:05 2014 +0200
```

## Planned to support auto-correct and listed in [#743](https://github.com/bbatsov/rubocop/issues/743)
* BlockAlignment
* Lambda

## Should support auto-correct
* Loop
* CaseIndentation
* CommentAnnotation
* DotPosition
* EmptyLinesAroundAccessModifier
* EndOfLine
* EvenOdd
* FavorJoin
* FavorSprintf
* FavorUnlessOverNegatedIf
* FavorUntilOverNegatedWhile
* For
* IfUnlessModifier
* IfWithSemicolon
* LiteralInInterpolation
* MultilineIfThen
* OneLineConditional
* RaiseArgs
* RedundantException
* RegexpLiteral
* ScopeArgs
* SelfAssignment
* SymbolArray
* Tab
* TrailingComma
* WhileUntilModifier

## Would affect other files if auto-corrected
* ConstantName
* MethodName
* PredicateName

## Too difficult to get right
* Debugger
* EndAlignment
* ParenthesesAsGroupedExpression
* UnreachableCode
* UselessAssignment
* UselessComparison
* UselessSetterCall

## Impossible
* AsciiComments
* AsciiIdentifiers
* BeginBlock
* BlockNesting
* ClassAndModuleCamelCase
* CaseEquality
* ClassLength
* CyclomaticComplexity
* Documentation
* EndBlock
* Eval
* HandleExceptions
* HasAndBelongsToMany
* LineLength
* LiteralInCondition
* MethodLength
* ParameterLists
* RescueException

## Not yet decided
### Type 'Lint'
* AmbiguousOperator
* AmbiguousRegexpLiteral
* AssignmentInCondition
* ConditionPosition
* ElseLayout
* EmptyEnsure
* EndInMethod
* EnsureReturn
* InvalidCharacterLiteral
* ShadowingOuterLocalVariable
* UselessElseWithoutRescue
* Void

### Type 'Rails' (5)
* DefaultScope
* Output
* ReadAttribute
* Validation

### Type 'Style'
* AccessorMethodName
* BlockComments
* ClassVars
* Encoding
* FlipFlop
* GlobalVars
* MethodCalledOnDoEndBlock
* ModuleFunction
* MultilineBlockChain
* MultilineTernaryOperator
* NestedTernaryOperator
* OpMethod
* RedundantBegin
* RescueModifier
* SingleLineBlockParams
* TrivialAccessors
* UnlessElse
* VariableName

## Already support auto-correct
* AccessModifierIndentation
* ActionFilter
* Alias
* AlignArray
* AlignHash
* AlignParameters
* AndOr
* Attr
* Blocks
* BracesAroundHashParameters
* CharacterLiteral
* CollectionMethods
* ColonMethodCall
* ClassMethods
* DefWithParentheses
* DeprecatedClassMethods
* EmptyLineBetweenDefs
* EmptyLines
* EmptyLinesAroundBody
* EmptyLiteral
* FinalNewline
* HashMethods
* HashSyntax
* IndentArray
* IndentationConsistency
* IndentationWidth
* IndentHash
* LambdaCall
* LeadingCommentSpace
* MethodCallParentheses
* MethodDefParentheses
* NilComparison
* NonNilCheck
* Not
* NumericLiterals
* ParenthesesAroundCondition
* PerlBackrefs
* Proc
* RedundantReturn
* RedundantSelf
* Semicolon
* SignalException
* SingleLineMethods
* SpaceAfterColon
* SpaceAfterComma
* SpaceAfterControlKeyword
* SpaceAfterMethodName
* SpaceAfterNot
* SpaceAfterSemicolon
* SpaceAroundBlockBraces
* SpaceAroundEqualsInParameterDefault
* SpaceAroundOperators
* SpaceBeforeModifierKeyword
* SpaceInsideBrackets
* SpaceInsideHashLiteralBraces
* SpaceInsideParens
* SpecialGlobalVars
* StringConversionInInterpolation
* StringLiterals
* TrailingBlankLines
* TrailingWhitespace
* VariableInterpolation
* WhenThen
* WhileUntilDo
* WordArray
